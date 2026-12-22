# Portfolio: PnL, exposure, equity, and statistics

Source:
[portfolio.md](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/portfolio.md),
the [portfolio stubs](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/portfolio/__init__.pyi#L16-L138),
and the [`PortfolioAnalyzer` stub](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/analysis/__init__.pyi#L357-L401).
For a mutable overview, see the current
[Portfolio documentation](https://nautilustrader.io/docs/latest/concepts/portfolio/);
the pinned revision above remains authoritative for this reference.
Evidence level: **source read**, with the signatures below **introspected on
the `2.0.0rc11` wheel** and the example executed there; no upstream portfolio
test was run ([provenance](../provenance.md), [validation](../validation.md)).
Account internals are in [accounting](accounting.md); position math in
[positions](positions.md); DataFrame reports in [reports](reports.md).

## What it is

A **read-only Python query facade** over account and position-derived state
(`self.portfolio` in a registered [actor/strategy](actors.md), `engine.portfolio`
after a backtest). It exposes no initialize/reset/update commands; the Rust
engine mutates it. Exception: statistic registration. `account()` returns a
**detached copy**: verified on the wheel, `set_leverage` on the copy did not
change a fresh `account()`. Statistics recompute on every call; avoid hot paths.

## Python API surface (introspected)

All methods are `(self, /, ...)`. `Portfolio` cannot be constructed from Python
(`Portfolio()` raises `TypeError`); obtain it from `engine.portfolio` or `self.portfolio`.

| Method | Parameters | Failure behavior (source + observed) |
| --- | --- | --- |
| `realized_pnl`, `unrealized_pnl`, `total_pnl` | `instrument_id, [price=None,] account_id=None, target_currency=None` (`price` not on `realized_pnl`) | `None` |
| `net_exposure` | `instrument_id, price=None, account_id=None, target_currency=None` | `None`; magnitude, no direction |
| `realized_pnls`, `unrealized_pnls`, `total_pnls` | `venue=None, account_id=None, target_currency=None` | `RuntimeError` (observed) |
| `net_exposures` | `venue=None, account_id=None, target_currency=None` | `None` (observed); `{}` when flat |
| `mark_values`, `equity` | `venue=None, account_id=None` | `{}` on `Money` overflow; `equity(account_id=unknown)` → `{}` (observed) |
| `build_snapshot` / `snapshots` | `account_id` | `PortfolioSnapshot` or `None` / recorded list |
| `missing_price_instruments` | `venue, account_id=None` | list of `InstrumentId` |
| `account`, `balances_locked`, `instrument_initial_margins`, `instrument_maintenance_margins` | `venue=None, account_id=None` | single account; `None` if venue has several and no `account_id` |
| `net_position`, `is_net_long`, `is_net_short`, `is_net_flat` | `instrument_id, account_id=None` | |
| `is_completely_net_flat` / `is_initialized` | `account_id=None` / none | |
| `statistics` / `register_statistic` / `deregister_statistic` / `deregister_statistics` | none / `statistic` / `statistic` / none | `ValueError` if a balance leaves `Money` range |

`venue` + `account_id` that do not resolve to the same account raise
`ValueError` (observed: `venue OTHER and account_id SIM-001 do not resolve to
the same account`).

`PortfolioConfig(use_mark_prices=None, use_mark_xrates=None, bar_updates=None,
convert_to_account_base_currency=None, equity_curve=None,
min_account_state_logging_interval_ms=None, debug=None, snapshot_interval_ms=None)`:
the wheel signature shows `None`; the documented effective defaults
(`use_mark_prices=true`, `convert_to_account_base_currency=true`,
`equity_curve=true`) are **source read**, not introspected.

## Key semantics

- **Currency conversion** ([§L6-L107](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/portfolio.md#L6-L107)):
  the eight PnL/exposure methods accept `target_currency`; conversion uses
  cached `MID` xrates (`MARK` first with `use_mark_xrates`). One missing price
  or xrate invalidates the whole collection: never partial or mixed results.
  Multi-account queries without `target_currency` may return several currency
  keys; single-value methods return `None` if they cannot resolve one currency.
- **Price override** (`price=`) is a fresh calculation; it does not replace cached values.
- **Valuation price fallback** ([§L171-L191](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/portfolio.md#L171-L191)):
  mark (if `use_mark_prices`) → side quote (`BID` long, `ASK` short) → last
  trade → last bar close (needs `bar_updates`). Otherwise the last valid price
  is carried (`stale_instruments`); never-priced positions go to
  `missing_price_instruments` / `unpriced_instruments` and are **excluded** from sums.
- **Equity** ([§L133-L169](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/portfolio.md#L133-L169)):
  `balances_total` plus, by account type: cash/betting position marks; calculated
  margin: premium marks + unrealized PnL; reported margin: unrealized PnL. Observed:
  margin account total `1000012.00` + unrealized `18.00` = equity `1000030.00 USD`.
  Reported-account equity may differ from venue equity (no normalization).
- **Snapshots/equity curve** ([§L209-L242](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/portfolio.md#L209-L242)):
  `equity_curve=true` records at account registration, each UTC midnight, and
  shutdown; `build_snapshot()` does not add to `snapshots()` (observed: 2
  recorded, first with `is_registration=True`). `snapshot_interval_ms` is opt-in.
- **Missing-price tracker** warns once per instrument per scope; cleared when a venue goes flat.

## Statistics and returns ([§L293-L414](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/portfolio.md#L293-L414))

- `statistics()` → `PortfolioStatistics` with `pnls` (by currency), `returns`,
  `general`, `returns_series`. Same categories as `BacktestResult.stats_*`.
- Custom: subclass `PortfolioStatistic` (wheel signatures:
  `calculate_from_returns(returns: dict[int, float])`,
  `calculate_from_realized_pnls(realized_pnls: list[float])`,
  `calculate_from_positions(positions: list[Position])`,
  `calculate_from_returns_with_benchmark(returns, benchmark)`, each → `float | None`;
  `name` property). Name defaults to split class name (`TradeCount` → "Trade
  Count", observed). Keep it pure: mutating the portfolio inside panics.
- A standalone `PortfolioAnalyzer()` keeps its own registrations.
- **Returns**: portfolio returns (daily equity change) need complete snapshots on
  ≥ 2 distinct UTC dates and one common currency; otherwise position returns are
  used. `analyzer.returns()` resolves that preference.

**rc11 breaking change** ([RELEASES.md L23](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/RELEASES.md#L23)):
`PortfolioAnalyzer.add_return()` was removed; use
`add_position_return(timestamp, value)`. Verified on the wheel:
`hasattr(PortfolioAnalyzer, "add_return")` is `False`,
`add_position_return` exists. Other analyzer methods: `add_positions(positions)`,
`add_trade` / `record_trade(position_id, ts_event, realized_pnl)`,
`position_returns()`, `portfolio_returns()`, `returns()`, `realized_pnls(currency)`,
`total_pnl(currency, unrealized_pnl)`, `get_performance_stats_*`, `reset()`.

## Practical example

Executed on the 2.0.0rc11 wheel, appended to the backtest setup in
[reports](reports.md#practical-examples) (NETTING margin account, AUD/USD
BUY → SELL → BUY, `2 USD` fixed fee, no USD/EUR xrate in the cache):

```python
from nautilus_trader.analysis import PortfolioStatistic
from nautilus_trader.model import Currency, Price
portfolio = engine.portfolio
account = portfolio.account(venue=SIM)  # detached copy; call again for fresh state
print(portfolio.realized_pnl(AUDUSD.id))  # 12.00 USD: archived cycle 14.00 + open cycle -2.00
print(portfolio.unrealized_pnl(AUDUSD.id), portfolio.unrealized_pnl(AUDUSD.id, price=Price.from_str("0.71000")))
print(portfolio.net_exposure(AUDUSD.id), portfolio.is_net_long(AUDUSD.id))
print(portfolio.equity(venue=SIM), portfolio.missing_price_instruments(SIM))
snapshot = portfolio.build_snapshot(account.id)  # not added to portfolio.snapshots()
print(snapshot.total_equity, snapshot.is_stale, len(portfolio.snapshots(account.id)))

EUR = Currency.from_str("EUR")  # no USD/EUR xrate in this cache
print(portfolio.realized_pnl(AUDUSD.id, target_currency=EUR))  # None
try:
    portfolio.realized_pnls(venue=SIM, target_currency=EUR)
except RuntimeError as e:
    print("RuntimeError:", e)


class TradeCount(PortfolioStatistic):
    def calculate_from_realized_pnls(self, realized_pnls: list[float]) -> float | None:
        return float(len(realized_pnls))


portfolio.register_statistic(TradeCount())
print(portfolio.statistics().pnls["USD"]["Trade Count"])  # 2.0
```

Observed: `12.00 USD`; `18.00 USD 938.00 USD`; `70080.00 USD True`;
`{USD: 1000030.00 USD} []`; `[Money(1000030.00, USD)] False 2`; `None`;
`RuntimeError: failed to calculate realized PnLs` (with WARN logs about
insufficient USD/EUR xrate); `2.0`.

## Questions for the navigator

- Which currency should aggregates be reported in, and where do xrates come from?
- Mark prices or quotes for valuation (`use_mark_prices`, `use_mark_xrates`)?
- Is an equity curve needed (`equity_curve`, `snapshot_interval_ms`)?
- How should the strategy react to `None`, `RuntimeError`, or missing-price instruments?
- Which statistics matter, and how are empty/insufficient inputs defined?

## Pitfalls

- Treating `None`/`{}` as zero PnL or exposure; it means "not computable".
- Holding a `portfolio.account()` copy and expecting it to update.
- Reading `net_exposure` as signed; it is a magnitude.
- Expecting `equity()` to include unpriced positions; check `missing_price_instruments` first.
- Calling `statistics()` on every tick.
- Using `PortfolioAnalyzer.add_return()` (removed in rc11).

## Checklist

- [ ] Output currency and xrate source decided; conversion failures handled.
- [ ] `venue`/`account_id` scope explicit for multi-account venues.
- [ ] `PortfolioConfig` choices recorded by the navigator, not copied from docs.
- [ ] Custom statistics pure, return `float | None`, registered before the run.
- [ ] Return-series choice (portfolio vs position) understood for the reported metrics.
