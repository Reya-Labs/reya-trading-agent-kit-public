# Margin, liquidation and sizing by risk

The matching engine decides whether an order is admitted, and the chain (Core) liquidates an account below its liquidation margin. Before it trades, an assistant needs to know how much room the account has, where each position liquidates, whether the engine would take the order and how large an order can be.

## Where the figures come from

- **The account now: Reya's API.** `query margin` and `query positions` (and `data state`) show the API's own valuation of the account, `GET /v2/wallet/{address}/accountSummaries` and `GET /v2/wallet/{address}/positionRisk`: equity as the Reya app shows it (before collateral haircuts), the margin balance (after them, which margin is measured against), liquidation and initial margin, margin usage, free collateral, and each position's mark, notional, PnL, funding since its size last changed, liquidation margin and liquidation price. The initial-margin figures are meant to match what order entry enforces; the liquidation figures follow the chain. The kit adds only arithmetic on these figures (`margin_buffer_usd`, `health_usd`, `liquidatable`, `distance_to_liquidation_pct`). When the API cannot value the account, the figures are unavailable with the reason, never the kit's own or older ones ([below](#when-the-api-cannot-value-the-account)).
- **An order before it is sent: the kit's port of the engine's check.** The order preview's verdict, its account after the fill and sizing by margin are rebuilt from public V2 data, because no endpoint answers them. The admission logic is a port of the engine's risk engine (source revision `4d8ed012`) and is tested with vectors from the engine's own tests. The before/after equity, usage and liquidation follow Core's definitions, and their vectors are derived from Core (`agent_kit/tests/test_margin.py`). These are kit estimates: the engine's verdict is final, and some of its inputs are not published on V2 (see [What the kit cannot see](#what-the-kit-cannot-see)).
- **Paper accounts: the same port**, applied to the virtual ledger, which the API does not know ([Paper trading](#paper-trading)).

## How the engine admits an order

All amounts are rUSD (shown as USDC in the app). Cash is rounded down and requirements are rounded up, to rUSD's 6 decimals.

| Figure | Formula |
| -- | -- |
| Real balance (RB) | Σ collateral × price × (1 − haircut) (a debt × price / (1 − haircut)), plus realized PnL, funding and ADL cashflows. rUSD counts at 1. For equity and liquidation (Core), every collateral counts, withdrawal-only included. For the pre-trade check only, the engine gives no credit to USDC, deUSD, sdeUSD, the LM receipts (rSelini, rAmber, rHedge, rKeyrock, rFlow), REYA and sREYA. |
| Margin balance (MB), the order preview's equity | RB + Σ position × (mark − average entry) |
| Liquidation margin (LM) | Σ s × \|position\| × mark, where s is the market's `liquidation_margin_parameter` |
| Initial margin (IM) | IM multiplier × LM. The multiplier is 1.3 on every mainnet market (`initial_margin_parameter` = 1.3 × s). |
| Settlement reserve | 1% × Σ \|qty\| × price over the order (at its limit price) and the account's matched-but-unsettled fills. It is charged on each order, not on the position. |

The engine projects the order as fully filled at its limit price:

- **MB_floor** = MB + min(0, qty × (mark − limit)), less one native unit (0.000001) per position and per fill for Core's rounding. A market buy with 1% slippage is charged that full 1% up front.
- **RB_floor** = the same, plus the loss at mark on any part of the position the order closes.
- **Health h** = min(MB_floor − LM, RB_floor).

The verdict, first failure wins:

1. **Before the order:** h ≥ 0, or *"This account is X rUSD below its liquidation safety threshold. Add collateral before placing another order."* (`ACCOUNT_BELOW_LIQUIDATION_MARGIN_ERROR`). This applies to every order, closes included.
2. **Before and after:** MB_floor ≥ IM, or *"Insufficient margin: the account is X rUSD below the initial margin requirement for this order…"*.
3. **After:** h ≥ reserve, or *"Insufficient margin: this order would leave the account X rUSD below its settlement reserve…"*.

Steps 2 and 3 both return `ACCOUNT_BELOW_INITIAL_MARGIN_ERROR`; the message tells them apart.

- An order with the reduce-only flag, and every TP/SL, owes step 1 only. An opposing order *without* the flag is ordinary, owes all three steps, even if it only reduces.
- A resting limit order is checked at placement only if it crosses the book. Otherwise each fill is checked at its own price (steps 2 and 3); a fill that fails cancels the order.
- The chain liquidates when MB < LM.

### Positions in different markets add up

Long and short net only within one market: a market's requirement is on the account's net position there. Across markets the requirements are summed (the Σ over markets above), so a position in one market never lowers another market's requirement. A short in one market held against a long in another on the same account is extra exposure for margin: it adds its own liquidation margin, even when the two are correlated and the pair swings less in P&L. The preview's `margin` block shows the effect before the order (`margin_usage_after`, `liquidation_price_after_usd`); compare them with `query margin` now.

## What this means on mainnet

IM is only 1.3 × LM, so on the 25x and 40x markets the 1% reserve, not initial margin, caps a single order. Largest single order from a flat account, as a multiple of equity:

| Market | Published `max_leverage` | Limit at the mark | Market order, default 1% slippage |
| -- | -- | -- | -- |
| BTC | 40 | 34.2x | 25.4x |
| SPY, ETH (25x markets) | 25 | 24.5x | 19.7x |
| 15x markets | 15 | 15.0x (IM binds) | 13.0x |

- Never size an order as equity × `max_leverage`. V2 publishes `max_leverage = round(1 / IM)`, which can be above the real limit: SPY shows 25 while 1 / IM is 24.997.
- The reserve is per order, so a position can approach the IM limit over two orders. Tighter slippage on a market order allows a larger size.

## Markets whose underlying closes

Equity, index and commodity perps (`categories` other than `CRYPTO` in `query market info`) follow an underlying market with trading hours. Reya trades them around the clock on their mark while the underlying is closed, at weekends, on holidays and, for equities and equity indices, overnight. The mark can stay still and then move in one step when the underlying reopens, and their books are thinner than the large crypto markets. A stop-loss fires on the mark, so it closes at the first mark after the gap, possibly well past its trigger, or not at all if the book cannot fill its limit: it is no guard through a gap, and a liquidation can follow the same step. Scheduled high-impact releases (inflation figures, jobs reports, rate decisions) can move any market in one step the same way. The kit marks these markets with `market_hours_warning` on orders and positions; it has no release calendar.

## What the pre-trade check reads from V2

The order preview, sizing and paper rebuild the account from these inputs; `query margin` and `query positions` read none of them for their figures.

| Input | Source | Treatment |
| -- | -- | -- |
| Collateral | `accountBalances` (net deposits + settled PnL, funding and ADL included), `assetDefinitions`, `assetOraclePrices` | As Core: a holding at price × (1 − haircut), a debt at price / (1 − haircut), whatever the asset's V2 `status` (`WITHDRAWAL_ONLY` is a deposit policy). The pre-trade check withholds the engine's zero-credit list (above), which is the engine's own list (its collateral table, `collateral_sources.rs`), not V2's status: the engine credits USDe and sUSDe. |
| Positions | `positions` (ADL-adjusted qty, average entry) and `perpMarkets/summary` marks | Exact formula. |
| Funding | Already in the rUSD real balance | Not added again (below). |
| LM rate, IM multiplier | `perpMarketDefinitions` | s as published; multiplier = IM / LM rate. |
| Reserve rate | Not on V2 | Pinned at 1%, the engine's V1 policy constant. |

**Funding.** V2's rUSD `realBalance` is net deposits plus each position's settled PnL, which includes funding and ADL cashflows up to the latest market trackers (the API computes it as Core's `updatePerpPosition` does). Core's real balance and the engine's include the same cashflows, so the kit adds nothing: equity is the real balance plus PnL at mark. Before 0.12.27 the kit also subtracted −(market funding value − average entry funding value) × position, counting paid funding twice (deposits 10,000, a long of 1 BTC at 100,000 that paid 50: real balance 9,950, Core's equity 9,950, the kit's 9,900). Funding accrued since the API last read the trackers is not visible; it is seconds of funding.

## What the kit cannot see

- **Matched fills that have not settled yet.** These last seconds, up to the engine's 60-second indexing grace. The engine adds their notional to the reserve, their worst case to the exposure, and their adverse price to equity. The kit does not see them. The gap is zero once the account has had no fill for about a minute; wait for the previous fill to show in `query positions` before sizing the next order.
- **Mark moves** between the kit's read and the engine's check.
- **ADL base multipliers.** These are not on V2; the kit assumes none, which holds unless the market has had an ADL. ADL cashflows already settled are in the real balance.
- **Collateral price skew.** The engine values collateral from its live price feed, the kit from V2's oracle prices.

With no unsettled fills, the only gap is price movement in that window. A kit refusal is therefore reliable. When the kit says an order fits, it can be wrong only if a fill is in flight or the mark moved more than the headroom; the engine then rejects the order, and nothing fills.

The API's own figures (`query margin`, `query positions`) cover settled positions only too: a fill matched seconds ago is not in them yet.

## Commands

### `query margin`

Every figure is the API's (`accountSummaries` for the account, `positionRisk` for its positions) under the kit's field names, except the four the table calls the kit's arithmetic. The table gives each one's rounding; a figure it calls exact is the API's decimal as a JSON number.

| Field | Meaning |
| -- | -- |
| `equity_usd` | Equity as the Reya app shows it (`equity`): the account's value before collateral haircuts, each collateral at its oracle price (a debt at its price), + unrealized PnL at mark. Never below `margin_balance_usd`, and equal to it for an account holding only rUSD. For display: no margin figure uses it. Rounded down to the cent; `null` while the API does not send it ([below](#before-the-api-sends-equity-and-fundingsincechange)). Before 0.18.0 `equity_usd` was the margin balance. |
| `margin_balance_usd` | Margin balance: collateral after haircuts + unrealized PnL at mark (`marginBalance`). Rounded down to the cent. Every margin figure below is measured against it. |
| `real_balance_usd`, `effective_collateral_usd` | Collateral after haircuts (`collateralValue`): rounded down to the cent, and rounded to 4 places. It already includes realized funding and ADL cashflows. |
| `unrealized_pnl_usd` | Unrealized PnL at mark (`unrealizedPnl`). Rounded down to the cent. |
| `unsettled_funding_estimate_usd` | 0: funding is already in the collateral, and the kit adds none |
| `liquidation_margin_req_usd` | LM (`liquidationMarginRequirement`), exact; the chain liquidates when the margin balance falls below it |
| `initial_margin_req_usd` | IM (`initialMarginRequirement`), exact; new exposure needs a margin balance at or above it |
| `margin_usage`, `margin_usage_pct` | LM / margin balance (`liquidationMarginRatio`), rounded up to 4 places (2 for the percentage); 1 (100%) is liquidation. `null` when the margin balance is not positive. |
| `liquidatable` | The kit's arithmetic: margin balance < LM |
| `margin_buffer_usd` | The kit's arithmetic: margin balance − LM, rounded down to the cent (before 0.8.0 this was collateral − LM, without PnL) |
| `initial_margin_buffer_usd` | margin balance − IM, the API's `freeCollateral`, rounded down to the cent; negative is an initial-margin deficit. Not an order-size quote or a withdrawal limit: size orders with the preview. |
| `health_usd` | The kit's arithmetic: min(margin balance − LM, collateral) less the engine's rounding allowance (0.000001 per position), rounded down to the cent. This is the engine's health test with no order, on the API's figures: below 0 the engine rejects every order, closes included. |
| `updated_at`, `prices_updated_at` | When the API valued the account, and the source time of the oldest price it used (Unix ms; `null` when it needed none) |
| `positions[]` | Each position's `symbol`, `side`, `qty` and `avg_entry_price` (the API's strings); `mark_price_usd`, `unrealized_pnl_usd`, `funding_since_change_usd` and `liq_margin_req_usd` (exact); `notional_usd` (rounded to 4 places); `unsettled_funding_estimate_usd` (0); `liq_margin_param` (the market's published rate; `null` if market definitions could not be read); `liquidation_price_usd` (the API's string, trailing zeros dropped); `distance_to_liquidation_pct` (the kit's arithmetic, rounded down to 2 places); and `has_correlated_collateral` |
| `collateral_breakdown[]` | Each collateral the account holds: `asset` and `balance`. The API values the total only, so there is no per-asset value or credit. |
| `assumptions` | Where the figures come from and what they leave out |

**Liquidation price** is the API's estimate, cross margin: the price in that market at which the margin balance equals the liquidation margin, with every other mark and funding unchanged, rounded onto the tick toward the mark. `has_correlated_collateral: true` says the account holds collateral whose price follows that market (WETH or wstETH against an ETH position, WBTC against BTC). An estimate that holds that collateral's price fixed reads farther from the mark than liquidation is for a long holding it (nearer, for a debt in it); the API's estimate moves it with the mark once the server has that change, and the kit's own figures (order previews, paper) already do. With it moving, a short the collateral outweighs is liquidated on a fall, below the mark. `null` means no positive price is the boundary, which is not the same as safe. `distance_to_liquidation_pct` is how far the mark must move against the account to reach it, rounded down; it is negative when the account is already past the line. For a position with `has_correlated_collateral`, the direction comes from the account's figures, so it is `null` when those were valued at other prices than the position (the two are separate reads).

**`funding_since_change_usd`** is the funding a position has received (positive) or paid since its size last changed (a fill, a liquidation or an ADL unwind): the funding the chain has not settled yet. It settles into the balance at the next change and starts again from zero. It is already in the collateral, and so in `margin_balance_usd` and `equity_usd`: never add it to them. Funding settled at earlier changes is in the balance and is not reported per position.

The account figures and the positions are two reads a moment apart, so their PnL can differ by the mark's move in between.

#### Before the API sends `equity` and `fundingSinceChange`

The API adds `equity` and `fundingSinceChange` in its version 3.7.7; a deployment that has not taken it yet sends no `equity`, and `fundingPnl` (funding since entry) in place of `fundingSinceChange`. There, `equity_usd` and `funding_since_change_usd` are `null` (in `query positions` and `data state` too), never the margin balance or the earlier funding figure, and every other figure shows as usual.

#### When the API cannot value the account

The API answers HTTP 503 (`SERVICE_UNAVAILABLE_ERROR`) rather than partial figures when a price or market input it needs is missing, including a mark older than 60 seconds. `query margin` then fails (exit 1) with `error_code: "VALUATION_UNAVAILABLE"`, the reason in `error`, `http_status` and, when the API sent one, `api_error_code`; a 503 without the API's code (a gateway or maintenance page) says the service is unavailable instead. It does the same for a perp account the API returns no valuation for. It never shows the kit's own or older figures in their place: read again after a few seconds. An edge ban (HTTP 429) or a regional block (HTTP 403) is not a valuation failure: it keeps its usual `EDGE_RATE_LIMITED` or `REGION_UNAVAILABLE` ([error codes](error-codes.md)).

### `query positions`

Each position adds the API's valuation of it: `mark_price`, `mark_updated_at` (the source time of the oldest price the API used), `estimated_unrealized_pnl_usd`, `funding_since_change_usd`, `liquidation_price_usd`, `distance_to_liquidation_pct` and `has_correlated_collateral`, plus the account's `account_margin_usage`. The positions themselves are the position record and are always returned. The kit shows a valuation only when it is of exactly these positions: the same markets, sides, sizes and last fills (`lastTradeSequenceNumber`). When a fill lands between the two reads (a position opened, changed or closed) or the valuation has not caught up with one, every position's valuation fields and `account_margin_usage` are `null`, with `margin_unavailable_reason` saying why: liquidation prices are cross margin, so one fill moves them all. The same holds when the API could not value the account.

### `--preview` and live orders: the `margin` block

`order market`, `order limit` and `order modify` return a `margin` block computed for a full fill at the order's limit price (the slippage bound for market orders):

- `engine_check`: `ok`; `tight` (admitted, but with less spare than the headroom); or the engine's reason, one of `below_liquidation_threshold`, `below_initial_margin` or `below_settlement_reserve`. The reason comes with `engine_error_code`, `engine_message` (the engine's own text) and `shortfall_usd`.
- **Before and after the fill:** `equity_before_usd` and `equity_after_usd` (after the fill at the limit price, less the estimated taker fee); `margin_usage_before` and `margin_usage_after`.
- **The engine's projection:** `liquidation_margin_after_usd`, `initial_margin_after_usd`, `settlement_reserve_usd`, `health_after_usd`, `reserve_headroom_usd` (h − reserve).
- **Liquidation after the fill:** `liquidation_price_after_usd` and `distance_to_liquidation_after_pct` for this market. Collateral whose price follows the market (WETH with ETH, WBTC with BTC) moves with its mark, every other collateral price is held.
- `after_fill_basis`: the basis of every `*_after` figure, a full fill at the limit price. For an order that opens or adds to a position this is the worst case: a fill at a better price or a partial fill leaves margin usage lower and the liquidation price further from the mark. A market order's limit is its slippage bound, so the gap is largest there. On devnet, a BTC market order sized with `--max_size` at the default 1% slippage previewed `margin_usage_after` 0.61 and left 0.50 after the fill. Report these figures as "up to" (margin usage up to 61%), and read `query margin` after the fill for the actual ones. This does not hold for an order that reduces a position: a partial close leaves more of the position open, and can leave more usage than the preview.
- `max_qty`: the largest size the engine would admit at this price, less the headroom. Only for an order that opens or adds to a position.
- **Assumptions used:** `headroom_rate`, and `taker_fee_rate_assumed` (the highest tier rate; `null` if fee tiers could not be read).
- **Notes, when they apply:**
  - `engine_checks_at` (limit orders): when the engine checks it.
  - `note`: a reduce-only order that step 1 would reject is still sent.
  - `reduce_only_hint`: an order that only reduces the position but lacks `--reduce_only`.

A predicted reject of an ordinary order is refused before anything is sent, with `refused_by` check `engine_margin` and the engine's message. The verdict uses the engine's collateral credit; the `*_before`/`*_after` equity, usage and liquidation figures use Core's. `--skip_margin_check` sends it anyway; use it only when the kit is stricter than the engine (for example, a collateral the engine credits that this kit version does not) and the user confirms. It is unavailable inside the runner. Reduce-only orders, `close_all` and TP/SL are never refused for margin. If a sent order fails (the venue rejects it, or the reply is lost), the error result keeps the computed figures and the `margin` block next to the venue's `error`, `error_code` and `message`, so the kit's `engine_check` and `shortfall_usd` can be read against the engine's reply. Exit codes and `client_order_id` are unchanged.

The `margin` block's figures are the kit's own, not the API's: `equity_before_usd` and `margin_usage_before` are the kit's computation from V2 balances, marks and oracle prices (above). `equity_before_usd` is a margin balance, after haircuts: compare it with `query margin`'s `margin_balance_usd`, not `equity_usd`. They can differ by the mark's move between the reads, and wherever the API values the account differently.

### Sizing: `--max_size` and `--usage`

`order market` and `order limit` accept one of `--qty`, `--notional`, `--max_size` or `--usage U`:

- `--max_size`: the largest size the engine would admit at the order's limit price, leaving the headroom spare.
- `--usage U` (0 < U < 1): the largest size that leaves margin usage at or below U after a full fill at the limit price, including the estimated fee. Never more than `--max_size`.

Both stay within any `REYA_MAX_LEVERAGE` and `REYA_MAX_ORDER_NOTIONAL` the user set in `.env`, unless `--allow_large` is given. The kit sets neither by default, so they size up to what the engine admits. The result carries `sizing`, with `sized_by`, `target_usage`, `size_limited_by` (`engine_margin`, `usage`, `max_order_notional` or `max_leverage`) and `qty_by_limit`. Both options size an order that opens or adds to a position, so they refuse `--reduce_only` and the side that reduces.

`REYA_MARGIN_HEADROOM` (`.env`, default `0.002`) is the spare amount sizing leaves, as a fraction of the market's position notional after the fill. It covers the mark moving between the kit's read and the engine's check. `0` sizes to the engine's exact limit.

## Paper trading

Paper admits orders with this model, applied to its virtual rUSD ledger: the same three checks, messages and error codes, the `margin` block on every order result, and `--max_size` / `--usage` sizing (default headroom; `REYA_MARGIN_HEADROOM` is ignored). `paper state` and `paper refresh` add a `margin` block (`equity_usd`, `liquidation_margin_req_usd`, `initial_margin_req_usd`, `margin_usage`, `liquidatable`, `margin_buffer_usd`, `health_usd` and the rest) and each position's `liquidation_price` and `distance_to_liquidation_pct`. Paper's cash does not include funding, so paper adds it exactly from V2's funding values, and it liquidates the whole virtual account when equity falls below the liquidation margin. [paper-trading.md](paper-trading.md#how-faithful-it-is) lists where it can differ from live.
