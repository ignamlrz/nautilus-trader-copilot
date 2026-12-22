# Backtesting: workflow, execution assumptions, and limits

Reference for planning and reviewing NautilusTrader v2 backtests. The pinned
overview is
[backtesting/index.md](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/backtesting/index.md).
The supplied [current backtesting guide](https://nautilustrader.io/docs/latest/concepts/backtesting/)
is useful for navigation, but is mutable and does not replace the pinned
revision. Evidence here is **source read**: Python stubs and selected upstream
tests were inspected, but backtesting behavior was not exercised on the wheel
for this reference beyond the `BacktestEngine` methods listed in
[Python testing](../../python-testing.md). Relevant upstream test paths
are listed as research pointers, not as inspected or executed evidence. See
[provenance](../../provenance.md) and [validation](../../validation.md).

Backtesting replays historical data through the framework's engines, cache,
message bus, portfolio, actors, and strategies with simulated execution. It
does not replay the historical strategy's actual effect on the market and
does not establish that future or live performance will match the simulation.
This is a decision guide, not a trading configuration or a verified recipe.
The navigator decides every strategy, data, venue, risk, and execution
assumption.

## Decide the API level

| API | Choose when | Main control |
| --- | --- | --- |
| `BacktestEngine` (low-level) | You need direct component/venue setup, non-catalog data, or manual control of in-memory/streamed batches | Add instruments, venues, components, and data explicitly; run the engine |
| `BacktestNode` (high-level) | Data is in a `ParquetDataCatalog`, automatic chunk loading is useful, or runs are described by configs | `BacktestRunConfig` composes venue, data, and engine settings; the node loads and runs each configured run |

Both APIs simulate a backtest; neither makes the data or fill model more
realistic by itself. Resolve catalog path, in-memory limits, repeated-run
needs, and component registration before choosing. Public Python classes are
under `nautilus_trader.backtest`; their config classes are exported from
`nautilus_trader.config`.

## Backtest workflow

1. **Approve the question being tested.** State the strategy behavior,
   instrument universe, date range, comparison baseline, and what result would
   count. Do not let a favorable metric redefine the question after the run.
2. **Verify the inputs.** Confirm instrument definitions, source and
   granularity of data, timestamps, precision, missing periods, and whether
   the selected interval contains enough information for the execution claim.
3. **Choose the simulation topology.** Agree on venues, `book_type`, OMS and
   account type, starting balances, fee model, margin model, funding and any
   optional latency/fill/queue behavior. Do not silently copy live settings or
   use frictionless defaults as a production assumption.
4. **Select the API and load path.** Use the catalog-backed node for automatic
   chunking and declarative runs; use the engine for direct control or
   manually managed data. Confirm time bounds and that filters preserve
   complete events.
5. **Run and inspect.** Record the config, input identity, bounds, and
   assumptions alongside results. Review orders, fills, positions, account
   state, and performance summaries; an aggregate metric alone cannot explain
   an execution discrepancy.
6. **Challenge the assumptions.** Vary only navigator-approved assumptions,
   compare results, and state which conclusions depend on bars, queue
   estimates, probabilistic fills, fees, latency, or funding.

For a pair task, read the relevant API section below before preparing a test
list; use [Python testing](../../python-testing.md) for consumer-project test
boundaries.

## Data granularity must fit the venue

Data advances the backtest clock and drives both strategy callbacks and
simulated market state. The venue's `book_type` controls which data updates
the matching book. Data ignored by the matching engine can still advance time
and reach a subscribed component.

| Input | `L1_MBP` | `L2_MBP` / `L3_MBO` |
| --- | --- | --- |
| Quote ticks | Update the L1 book | Do not update the matching book |
| Trades | Can trigger matching | Can trigger matching |
| Bars | Can update/match only when bar execution applies | Do not update the matching book |
| Order-book deltas/batches | Ignored by matching | Update the book |
| Order-book depth | Updates the book | Updates the book |

L3 data represents individual orders, L2 aggregated price levels, L1 best
bid/ask, and trades/bars progressively less of the executable market path.
NautilusTrader does not derive L2/L3 liquidity from quotes, trades, or bars.
If the book type and available data do not match, orders may not fill as
expected even though the strategy receives callbacks. Read
[data and venues](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/backtesting/data-and-venues.md)
before selecting this combination.

### Bars and look-ahead

Bars contain OHLCV but not the time ordering of trades within the interval.
Execution bars require `ts_init` to represent the interval close. For
applicable external bars at an L1 venue, the matching engine simulates
synthetic OHLC updates before dispatching the completed bar to the strategy;
orders submitted by `on_bar` therefore do not participate in that bar's
earlier OHLC sweep. The configured high/low path is a deterministic heuristic,
not a reconstruction of the market path.

Do not use the current bar's open from its `on_bar` callback as if it were
known before that bar formed. NautilusTrader does not provide a native
next-bar-open fill mode. For L1 venues with `bar_execution=True`, `run()`
raises `RuntimeError` if a non-`MARK` external bar uses a non-time
aggregation (`TICK`, `VOLUME`, `VALUE`, ...); a `BacktestNode` only propagates
it with `BacktestRunConfig.raise_exception=True`. If the strategy depends on spread, intrabar order,
tight stops, or queue position, bars alone cannot substantiate that execution
claim. See
[bar execution](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/backtesting/bar-execution.md).

## Understand the execution sequence

For a market-data point, the pinned execution flow is:

1. The simulated exchange updates market state and attempts to match resting
   orders.
2. The data engine dispatches the input to subscribed actors and strategies.
3. The venue settles eligible commands generated by callbacks, iterating
   through commands and resulting events until no same-cycle command is due.

Thus a callback observes the incoming data after the exchange-side matching
for that data point. In rc11, strategy callbacks run after the operation that
published their events completes: callbacks for one venue settling pass run
after that pass, when the cache already holds every event of the pass (see
[callback delivery](../actors.md#callback-delivery-during-a-run)).
Zero-latency commands can settle in the same timestamp;
latency-delayed commands depend on their arrival time and settlement point.
Timer-only runs are possible, but the timer lifecycle and shutdown drain are
not interchangeable with a market-data event. See
[execution flow](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/backtesting/execution-flow.md).

## Fills are assumptions, not historical outcomes

Historical books remain immutable when simulated orders fill. The matching
engine may reuse displayed liquidity across iterations unless
`liquidity_consumption` is enabled; consumption tracks available size, not
priority in the real queue. A recorded trade proves that volume traded at a
price, not that a simulated order would have received that liquidity.

The navigator must choose whether the question depends on:

- `trade_execution` and aggressor-side trade evidence.
- `queue_position` estimates for displayed limit-order quantity ahead.
- A fill model for limit eligibility, slippage, or synthetic liquidity.
- `liquidity_consumption` to share displayed/traded size among simulated
  orders.
- Latency, price protection, and order-trigger behavior.

These controls interact with `book_type` and order type. For example,
probabilistic slippage applies to L1 fills, not L2/L3 depth-based prices;
synthetic fill-model books have their own liquidity assumptions. A fixed
fill-model random seed makes that model's draws reproducible, not all
execution ordering or runtime randomness. `NO_AGGRESSOR` trade ticks may
affect both sides when queue tracking is used and can be optimistic. Consult
[fill prices and matching](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/backtesting/fill-prices-and-matching.md),
[trade execution](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/backtesting/trade-execution.md),
and [fill models](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/backtesting/fill-models.md)
before approving any of these settings.

## Accounts, fees, margin, and funding

The simulated venue defines account type, OMS behavior, starting balances,
book type, and fee model. Margin behavior and funding settlements add further
assumptions. Choose each for the user-approved scenario; do not infer the
correct account, leverage, fee schedule, funding series, or margin model from
the instrument name or a sample config.

For a frictionless comparison, an explicit zero-fee model is a test
assumption—not a recommendation for a realistic estimate. Perpetual funding
requires the appropriate funding-rate data and settlement boundaries. See
[accounts and margin](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/backtesting/accounts-and-margin.md)
and the selected venue's pinned integration guide.

## Loading, streaming, and repeated runs

- **Low-level in-memory:** `BacktestEngine.add_data()` loads independent
  streams. With `sort=False`, call `sort_data()` before running unless a later
  sorted add restores readiness. Data replays in ascending `ts_init`; at equal
  `ts_init`, the stream from the earlier `add_data()` call goes first and
  items keep their input order. Registration order only breaks ties; set
  `ts_init` to actual availability time.
- **Low-level streaming:** `run(streaming=True)` pauses at the batch boundary;
  it does not finalize the trader or advance timers beyond that batch. Add
  the next batch, run again, and call `end()` after the final batch.
- **High-level catalog:** `BacktestNode` and `BacktestDataConfig` provide
  catalog-backed loading and automatic chunking. A non-`None` chunk size
  enables streaming. Order-book delta batching groups each event through its
  closing `F_LAST` delta by default; time bounds or row filters that cut an
  event can make it incomplete. Do not overlap queries, record writes, or
  catalog operations on the same `ParquetDataCatalog` instance; concurrent
  calls that need exclusive access can raise `RuntimeError`.
- **Independent experiments:** Prefer a fresh node for independent run
  configurations. `BacktestEngine.reset()` clears trading state and
  framework-owned component state (including timers and sequential order ID
  counters) but retains added data, registered venues, and components. It
  restores the instrument definitions present at the start of the run, keeps
  ones added with `add_instrument()`, and removes definitions introduced by
  replayed data. Component-owned state is cleared only by your `on_reset()`.
  Stateful custom models/modules may also retain state; use distinct
  instances when isolation is required. For process pools, use the `spawn`
  start method and build engines inside the workers.

Read
[APIs and repeated runs](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/backtesting/apis-and-runs.md)
for exact loading and lifecycle behavior. Do not split records sharing a
timestamp when the feature requires them to be processed together (notably
option settlement and book-delta events).

## Results and interpretation

`BacktestEngine.get_result()` and `BacktestNode.run()` expose backtest result
objects. The node also exposes order, fill, position, and account report
methods. Treat summaries, return statistics, and reports as outputs from a
specific dataset and simulation configuration, not evidence of future
profitability or live execution quality. Preserve the run config, data
identity, time bounds, engine version, and model assumptions with any
comparison.

Simulation modules can implement additional venue-side adjustments. Their
state and lifecycle matter across runs; they are optional and should not be
introduced unless the approved scenario requires them. See
[simulation modules](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/backtesting/simulation-modules.md).

## Backtest story checklist

- API level and data loading path approved.
- Instrument definitions, timestamps, precision, data coverage, and
  granularity checked.
- Venue `book_type` is compatible with the data used for matching.
- Account/OMS, balances, fees, margin, funding, and environment are explicit.
- Fill, queue, liquidity, latency, price-protection, and bar-path assumptions
  are explicit or intentionally left at documented settings.
- Time bounds and streaming boundaries preserve required complete events.
- The expected result is measurable and does not depend on look-ahead.
- Output reports and remaining model limitations are part of the review.

## Pinned source map

The concept's full reading order is in the upstream
[backtesting index](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/backtesting/index.md).
Selected upstream tests useful for researching contracts (not executed for
this reference):

| Test | Source evidence to inspect |
| --- | --- |
| [`test_backtest_engine_surface.py`](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/tests/unit/backtest/test_backtest_engine_surface.py) | Engine surface, streaming behavior, reset, and report examples |
| [`test_backtest_node.py`](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/tests/unit/backtest/test_backtest_node.py) | Catalog-backed node configuration, chunking, results, and disposal |
| [`test_fill_models.py`](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/tests/unit/backtest/test_fill_models.py) | Fill-model configuration and matching behavior |

Static reading of these tests does not prove the corresponding behavior. Run
the relevant test or consumer-project scenario on the selected runtime before
making a verification claim.
