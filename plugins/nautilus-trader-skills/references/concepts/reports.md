# Reports: DataFrames from orders, fills, positions, and accounts

Source:
[reports.md](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/reports.md)
and [`analysis/reporter.py`](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/analysis/reporter.py#L51-L238).
For a mutable overview, see the current
[Reports documentation](https://nautilustrader.io/docs/latest/concepts/reports/);
the pinned revision above remains authoritative for this reference.
Evidence level: **source read**, with the signatures below **introspected on
the `2.0.0rc11` wheel** (pandas installed) and the examples executed there; the
tearsheet and live reporting patterns were not executed; no upstream report
test was run ([provenance](../provenance.md), [validation](../validation.md)).
Statistics are explained in [portfolio](portfolio.md); visual output in
[visualization](visualization.md).

## What it is

`ReportProvider` (in `nautilus_trader.analysis`) turns cached orders, fills,
positions, and account states into pandas DataFrames. The same functions serve
backtest post-run analysis and live inspection. `nautilus_trader.analysis`
imports without pandas; a missing pandas raises `ImportError` only when a report
is generated (source read). Each report returns an empty DataFrame when there is
no data (observed: `generate_fills_report([])` → shape `(0, 0)`). Reports are
for analysis; the Portfolio does **not** compute its statistics from them.

## API surface (introspected)

| Call | Signature | Rows / index |
| --- | --- | --- |
| `ReportProvider.generate_orders_report` | `(orders: list)` | one per order / `client_order_id` |
| `ReportProvider.generate_order_fills_report` | `(orders: list)` | orders with `filled_qty > 0`; `ts_init`, `ts_last` as datetimes |
| `ReportProvider.generate_fills_report` | `(orders: list)` | one per `OrderFilled` / `client_order_id`; `ts_event`, `ts_init` datetimes |
| `ReportProvider.generate_positions_report` | `(positions: list, snapshots: list \| None = None)` | one per position + snapshot / `position_id`; `is_snapshot` flag |
| `ReportProvider.generate_account_report` | `(account: Any)` | one per balance per `AccountState` / timestamp |
| `BacktestEngine.generate_*_report` | `(self, /)`; account: `(self, /, venue=None, account_id=None)` | reads the engine cache; positions report includes snapshots |
| `BacktestNode.generate_*_report` | `(self, /, run_config_id)`; account: `(self, /, run_config_id, venue=None, account_id=None)` | present on the wheel; not executed |
| `BacktestEngine.get_result` | `(self, /)` → `BacktestResult` | `stats_pnls`, `stats_returns`, `stats_general`, `returns_series`, totals |

Cache inputs (introspected): `cache.orders(...)`, `cache.positions(...)`,
`cache.position_snapshots(position_id=None, account_id=None)`,
`cache.account_for_venue(venue)` (may return `None`; guard before passing it).

## Behavior verified on the wheel

- `generate_account_report()` with neither argument raised
  `ValueError: At least one of 'venue' or 'account_id' must be provided`;
  `account_id` took precedence over a non-matching `venue`; an unknown account
  returned an empty DataFrame.
- Without `snapshots`, `ReportProvider.generate_positions_report` returned 1 row;
  with `cache.position_snapshots()` it returned 2 (archived cycle flagged
  `is_snapshot=True`, indexed by a generated `<position_id>-<uuid>`). Filter on
  `is_snapshot`, not the index. See [positions](positions.md) (snapshotting section).
- `stats_pnls["USD"]` contained `PnL (total)` and `Win Rate`; `stats_returns`
  contained `Profit Factor` and `Sharpe Ratio (252 days)`; `stats_general` had
  `Long Ratio`. Several return stats were `nan` for this tiny run.

## Doc vs wheel column notes

The source tables say "columns include"; the wheel returns more. Observed on
the wheel's positions report, the source-listed columns `signed_qty`, the three
currency columns, `replay_events`, `fill_voids`, `instrument_class`, and
`is_currency_pair` are absent:

- Positions report also carries `events`, `adjustments`, `trade_ids`,
  `venue_order_ids`, `buy_qty`, `sell_qty`, `cost_open`, `cost_close`,
  `qty_closed`, `realized_pnl_remainder`, `allows_negative_price`, `type`,
  precisions, `multiplier`, `is_inverse`. `ts_init`/`ts_last` stay int nanoseconds, `ts_opened` is
  a UTC datetime, `avg_px_open` a decimal string, `peak_qty` still named `peak_qty`.
- Fills report also carries `event_id`, `causation_id`, `reconciliation`, `info`; no `type`.
- Orders report for MARKET orders has no `price` column (order-type dependent).
- Account report index holds `ts_event` datetimes but is **unnamed** (`index.name`
  is `None`), unlike the source table's "Index - `ts_event`".

## Practical examples

Executed on the 2.0.0rc11 wheel. Setup used by this page and by
[portfolio](portfolio.md) and [positions](positions.md) (values illustrative, not policy):

```python
from nautilus_trader.backtest import BacktestEngine
from nautilus_trader.config import BacktestEngineConfig
from nautilus_trader.execution import FixedFeeModel
from nautilus_trader.model import AccountType, Money, OmsType, OrderSide, Price, Quantity, QuoteTick, Venue
from nautilus_trader.testkit.providers import TestInstrumentProvider
from nautilus_trader.trading import Strategy

SIM = Venue("SIM")
AUDUSD = TestInstrumentProvider.default_fx_ccy("AUD/USD", SIM)


class BuySellBuy(Strategy):  # quote 2: BUY, quote 4: SELL (flat), quote 6: BUY (reopens)
    def on_start(self) -> None:
        self.count = 0
        self.subscribe_quotes(AUDUSD.id)

    def on_quote(self, quote: QuoteTick) -> None:
        self.count += 1
        if self.count in (2, 4, 6):
            side = OrderSide.SELL if self.count == 4 else OrderSide.BUY
            order = self.order_factory.market(AUDUSD.id, side, Quantity.from_int(100_000))
            self.submit_order(order)


engine = BacktestEngine(BacktestEngineConfig())
engine.add_venue(  # illustrative values only; the navigator chooses venue, fees, and balances
    SIM, OmsType.NETTING, AccountType.MARGIN, [Money.from_str("1000000 USD")],
    fee_model=FixedFeeModel(Money.from_str("2 USD")),
)
engine.add_instrument(AUDUSD)
ns = 60_000_000_000
size = Quantity.from_int(1_000_000)
engine.add_data([
    QuoteTick(AUDUSD.id, Price.from_str(f"0.{70000 + 10 * i}"), Price.from_str(f"0.{70002 + 10 * i}"),
              size, size, i * ns, i * ns)
    for i in range(1, 9)
])
engine.add_strategy(BuySellBuy())
engine.run()
```

`add_venue` without `fee_model` raised `ValueError: Backtest venue requires an
explicit fee_model, including an explicit zero-fee model` on this wheel.

Engine reports (executed on the 2.0.0rc11 wheel, after the setup):

```python
fills = engine.generate_fills_report()  # one row per fill
print(fills[["order_side", "last_px", "last_qty", "position_id", "commission"]])

positions = engine.generate_positions_report()  # includes closed-cycle snapshots
print(positions[["side", "quantity", "peak_qty", "realized_pnl", "is_snapshot"]])

account = engine.generate_account_report(venue=SIM)  # venue or account_id is required
print(account[["total", "locked", "free", "currency"]])

result = engine.get_result()
print(result.stats_pnls["USD"]["PnL (total)"], result.stats_general)
```

Observed: 3 fills (BUY `0.70022`, SELL `0.70040`, BUY `0.70062`, each
`2.00 USD`); positions: snapshot `FLAT` `14.00 USD` + live `LONG 100000`
`-2.00 USD`; 4 account rows ending `total 1000012.00, locked 210.19`;
`12.0 {'Long Ratio': 1.0}`.

`ReportProvider` directly (executed on the 2.0.0rc11 wheel, after the setup;
the same calls apply to a live node's cache):

```python
from nautilus_trader.analysis import ReportProvider

cache = engine.cache
without = ReportProvider.generate_positions_report(cache.positions())
with_snapshots = ReportProvider.generate_positions_report(
    positions=cache.positions(),
    snapshots=cache.position_snapshots(),
)
print(len(without), len(with_snapshots))  # 1 2

account = cache.account_for_venue(SIM)
if account is not None:
    print(ReportProvider.generate_account_report(account).shape)
```

Observed: `1 2` and `(4, 10)`.

Not executed: `create_tearsheet(engine, output_path=...)` and
`create_equity_curve(...)` (plotly is not installed in the runtime; install the
`visualization` extra if the navigator wants them), and the source's periodic
`DataActor` timer pattern for live reporting (needs a live node; its
`ReportProvider` call is the one executed above). Where to write report files
and how often is a navigator decision.

## PnL accounting in reports ([§L204-L275](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/reports.md#L204-L275))

- Position PnL is in its cost currency; commissions in other currencies are
  separate. Cross-currency totals need conversion (`Portfolio.realized_pnls(target_currency=...)`
  or explicit xrates the navigator supplies; wrap float rates in `Decimal`).
- For totals across reopened cycles, add snapshot `realized_pnl` to the live
  position's (or use `Portfolio.realized_pnl`, which already does).

## Questions for the navigator

- Which reports are acceptance evidence, and which columns matter?
- Are archived cycles part of the reported totals?
- Which currency should totals use, and from which xrates?
- Live: how often, where to persist, and who consumes the files?
- Is the visualization extra (plotly) an allowed dependency?

## Pitfalls

- Omitting `snapshots` in `ReportProvider.generate_positions_report` and under-reporting PnL.
- Distinguishing snapshots by index instead of `is_snapshot`.
- Assuming report columns are fixed or typed as in the source tables (strings vs numbers, unnamed index).
- Passing `cache.account_for_venue(venue)` without a `None` check.
- Calling `generate_account_report()` on the engine without `venue`/`account_id`.
- Generating reports on hot paths; they rebuild from the in-memory cache each call.

## Checklist

- [ ] pandas available in the consumer runtime; plotly only if visual output is approved.
- [ ] Positions reports include snapshots when cycles can reopen.
- [ ] Column names verified on the consumer's runtime before asserting on them.
- [ ] Currency conversion for cross-currency totals agreed.
- [ ] Persistence/scheduling of live reports decided by the navigator.
