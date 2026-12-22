# Visualization: tearsheets and charts

Source:
[visualization.md](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/visualization.md),
[`analysis/config.py`](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/analysis/config.py#L302-L351),
[`create_tearsheet`](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/analysis/tearsheet.py#L805-L860), and the
[`config` re-export](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/config/__init__.py#L22).
For a mutable overview, see the current
[Visualization documentation](https://nautilustrader.io/docs/latest/concepts/visualization/);
the pinned revision above remains authoritative for this reference.
Evidence level: **source read**, with signatures **introspected on the
`2.0.0rc11` wheel**; one offline tearsheet example **executed** with
`plotly` 7.2.0 installed in an isolated path (not in the reference runtime);
static image export, custom chart renderers, `bars_with_fills`, and
`BacktestNode` input were **not executed**; no upstream test was run
([provenance](../provenance.md), [validation](../validation.md)).
Statistics shown in tearsheets come from [portfolio](portfolio.md) and
[reports](reports.md); runs come from [backtesting](backtesting/index.md).

## What it is / when it matters

Python-only post-run analysis (Rust has no tearsheets, see
[Rust capability matrix](rust.md#capability-matrix)): self-contained Plotly
HTML reports built from a completed `BacktestEngine`, a `BacktestResult`
(optionally with its retained `BacktestNode`), or precomputed statistics. It
matters when a story's acceptance criterion is a reviewable report, not when
trading behavior is under test.

**Dependencies.** The `visualization` extra declares `pandas`, `plotly>=7.2,<8`,
`kaleido>=1.5.2,<2`, and `simplejson` (read from the wheel metadata). Without
`plotly`, `create_tearsheet*` raises `ImportError` (verified). Without
`kaleido`, an output path with a static extension (`.png`, `.pdf`, ...) raised
`RuntimeError` asking for Kaleido (verified). Adding the extra is a project
dependency decision for the navigator.

## Key semantics

- Inputs ([Tearsheets](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/visualization.md#L29-L86)):
  engine → full data; `BacktestResult` alone → result-only; add `node=` for
  starting balances and cache-backed charts. A node whose run config disposes
  on completion raises `ValueError`; it needs `dispose_on_completion=False`.
- `output_path=None` returns the HTML string; otherwise writes and returns `None`.
- `currency`: for engine input, return charts need one currency; pass it for
  multi-currency runs. For `BacktestResult` it filters PnL/balances only
  ([Currency filtering](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/visualization.md#L117-L138)).
- Monthly/yearly returns are compounded by default; `compounding=False` reports
  simple returns against initial capital
  ([Monthly and yearly](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/visualization.md#L204-L228)).
  Which convention applies is a navigator decision.
- Themes: `plotly_white` (default), `plotly_dark`, `nautilus`, `nautilus_dark`;
  `register_theme` adds process-wide themes. An unknown theme is accepted by
  `TearsheetConfig` and fails at render with `KeyError` (verified).
- Benchmarks are plotted as-is; index alignment is the caller's job.
- `register_chart` registers standalone figure functions; `register_tearsheet_chart`
  registers renderers `(fig, row, col, returns, theme_config, **kwargs)` used via
  `TearsheetCustomChart(chart=name)`
  ([Custom charts](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/visualization.md#L337-L459)).
- HTML embeds all data and Plotly; files are several MB (the 4-point example
  below produced ~4.8 MB).

## Python API surface (introspected on the wheel)

| Callable | Signature |
| --- | --- |
| `create_tearsheet` | `(engine, output_path='tearsheet.html', title='NautilusTrader Backtest Results', currency=None, config=None, benchmark_returns=None, benchmark_name='Benchmark', node=None, run_config_id=None) -> str \| None` |
| `create_tearsheet_from_stats` | `(stats_pnls, stats_returns, stats_general, returns, output_path='tearsheet.html', title=..., config=None, benchmark_returns=None, benchmark_name='Benchmark', run_info=None, account_info=None, engine=None) -> str \| None` |
| `TearsheetConfig` | `(*, charts=<8 defaults>, theme='plotly_white', layout=None, title='NautilusTrader Backtest Results', include_benchmark=True, benchmark_name='Benchmark', height=1500, show_logo=True)` |
| `GridLayout` | `(*, rows=4, cols=2, heights=<factory>, vertical_spacing=0.08, horizontal_spacing=0.08)` |
| `Tearsheet*Chart` | keyword-only `title=None`; `MonthlyReturns`/`YearlyReturns` add `compounding=True`; `BarsWithFills` requires `bar_type: str`; `Custom` requires `chart: str`, `args={}` |
| `register_theme` | `(name, template, colors)` |
| `register_chart` | `(name, func=None)` |
| `register_tearsheet_chart` | `(name, subplot_type, title, renderer)` |
| `get_theme` / `get_chart` | `(name)`; `list_themes()`, `list_charts()` |
| `create_bars_with_fills` | `(engine, bar_type, title=None, theme='plotly_white', output_path=None)` |
| `create_monthly_returns_heatmap` / `create_yearly_returns` | `(returns, output_path=None, title=None, *, compounding=True, theme='plotly_white')` |
| `create_equity_curve` | `(returns, output_path=None, title='Equity Curve', benchmark_returns=None, benchmark_name='Benchmark', theme='plotly_white')` |

Default `TearsheetConfig().charts`: run info, stats table, equity, drawdown,
monthly returns, distribution, rolling Sharpe, yearly returns
(`bars_with_fills` is opt-in). `list_charts()` returned the seven figure
charts without `run_info`/`stats_table`.

## Example: offline tearsheet with a custom theme

Executed on the 2.0.0rc11 wheel, with `plotly` 7.2.0 on `PYTHONPATH` (no Kaleido).

```python
import pandas as pd

from nautilus_trader.analysis import (
    TearsheetConfig,
    TearsheetDrawdownChart,
    TearsheetEquityChart,
    TearsheetMonthlyReturnsChart,
    TearsheetStatsTableChart,
    create_tearsheet_from_stats,
    get_theme,
    register_theme,
)

returns = pd.Series(
    [0.01, -0.005, 0.002, 0.004],
    index=pd.date_range("2024-01-01", periods=4, freq="D", tz="UTC"),
)
register_theme("team", template="plotly_white", colors={
    "primary": "#003366", "positive": "#2e8b57", "negative": "#c41e3a",
    "neutral": "#808080", "background": "#ffffff", "grid": "#e5e5e5",
})
config = TearsheetConfig(
    charts=[TearsheetStatsTableChart(), TearsheetEquityChart(), TearsheetDrawdownChart(),
            TearsheetMonthlyReturnsChart(compounding=False)],
    theme="team",
)
path = create_tearsheet_from_stats(
    stats_pnls={"USD": {"PnL (total)": 12.5}},
    stats_returns={"Sharpe Ratio (252 days)": 1.1},
    stats_general={"Avg Winner": 5.0},
    returns=returns,
    output_path="offline.html",
    config=config,
)
print(path, sorted(get_theme("team")["colors"])[:4], config.chart_names)
```

Observed: `None ['background', 'grid', 'negative', 'neutral'] ['stats_table',
'equity', 'drawdown', 'monthly_returns']`, and `offline.html` was written.
The statistic values are placeholders, not results. Also executed in the same
environment: `create_tearsheet(engine, output_path=None)` on an empty
`BacktestEngine` run returned a `str`.

## Doc vs wheel / source

- **`TearsheetConfig` import.** It is defined in `nautilus_trader.analysis.config`
  and is the same object from `nautilus_trader.analysis` and
  `nautilus_trader.config` (verified `is`). At the rc8 reference it was
  already defined in `analysis/config.py`; rc11 only changed
  `config/__init__.py` to import it from `analysis.config` directly instead of
  via `analysis`. The page's `from nautilus_trader.config import TearsheetConfig`
  works on rc11.
- **Title default.** The page lists `title` as "Auto-generated"; the dataclass
  default is `'NautilusTrader Backtest Results'`. A non-default `config.title`
  wins; otherwise the function `title` is used, which `create_tearsheet`
  auto-generates for engine input when left at its default
  ([source](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/analysis/tearsheet.py#L2218)).
- **Registry.** The page says the registry contains all charts; `list_charts()`
  omits the two table charts.

## Questions for the navigator

- Is a tearsheet an acceptance artifact, or only exploratory? Should the
  `visualization` extra (and Kaleido for static images) be project dependencies?
- Engine, result-only, or result plus retained node (disposal trade-off)?
- Which currency, return convention (compounding or not), benchmark, and charts?
- Where are reports written, and may they contain run data that must not be shared?

## Pitfalls

- Expecting a tearsheet to validate trading behavior; it summarizes results.
- Running without `plotly` (ImportError) or exporting static images without Kaleido.
- Passing a disposed node, or omitting `currency` for multi-currency engines.
- Misaligned benchmark index; mixing compounded and simple return conventions.
- Theme typos only failing at render; global theme/chart registration collisions.
- Committing multi-MB HTML outputs into the project by accident.

## Checklist

- [ ] Dependency decision recorded (extra, Kaleido).
- [ ] Input type chosen; node disposal configured if needed.
- [ ] Currency, compounding, benchmark, and chart list agreed.
- [ ] Output location and sharing agreed.
