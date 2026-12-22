# Greeks: venue-provided and locally computed

Source:
[greeks.md](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/greeks.md),
the model stubs for [`GreeksData`](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/model/__init__.pyi#L2468-L2520),
[`OptionGreeks`](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/model/__init__.pyi#L4004-L4051),
[`YieldCurve`](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/model/__init__.pyi#L7997-L8017)
and the [Black-Scholes functions](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/model/__init__.pyi#L8951-L8999),
and the [`GreeksCalculator` stub](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/common/__init__.pyi#L1139-L1214).
For a mutable overview, see the current
[Greeks documentation](https://nautilustrader.io/docs/latest/concepts/greeks/);
the pinned revision above remains authoritative for this reference.
Evidence level: **source read**, with the signatures below **introspected on
the `2.0.0rc11` wheel** and the pricing-function example executed on that
wheel; `GreeksCalculator` was only constructed (no cached option data could be
loaded from Python) and no upstream test was run
([provenance](../provenance.md), [validation](../validation.md)).
Option instruments, chains, and subscriptions: [options](options.md).

## Two paths

| Criterion | Venue `OptionGreeks` | Local `GreeksCalculator` |
| --- | --- | --- |
| Computed by | Venue/broker (Bybit, Deribit, Derive, IB, OKX) | Local generalized Black-Scholes |
| Arrives | With market data (`on_option_greeks`, chains) | On demand from cache + clock |
| Shocks, beta weighting, portfolio aggregation | No | Yes |
| Backtest | Replayed `OptionGreeks` from the catalog | Cached prices or recorded custom data |
| Result type | `OptionGreeks` (native `Data`) | `GreeksData`, `PortfolioGreeks` (custom data) |

Venue values keep the venue's own scaling and record a `convention`
(`GreeksConvention.BLACK_SCHOLES` default, or `PRICE_ADJUSTED`). Local functions
scale **vega and rho per 1 percentage point** and **theta per day (1/365)**. Do
not mix the two without the navigator confirming conventions.

## Python API surface (introspected on the wheel)

| Member | Signature |
| --- | --- |
| `black_scholes_greeks` | `(s, r, b, vol, is_call, k, t, db_dr=0.0)` -> `BlackScholesGreeksResult` |
| `imply_vol` | `(s, r, b, is_call, k, t, price)` -> `float` |
| `imply_vol_and_greeks` | `(s, r, b, is_call, k, t, price, db_dr=0.0)` |
| `refine_vol_and_greeks` | `(s, r, b, is_call, k, t, target_price, initial_vol, db_dr=0.0)` |
| `BlackScholesGreeksResult` | `price, vol, delta, gamma, vega, theta, rho, itm_prob` |
| `GreeksCalculator` (`nautilus_trader.common`) | `(cache, clock)` |
| `.instrument_greeks` | `(instrument_id, flat_interest_rate=0.0425, flat_dividend_yield=None, spot_shock=0.0, vol_shock=0.0, time_to_expiry_shock=0.0, use_cached_greeks=False, update_vol=False, cache_greeks=False, ts_event=0, position=None, percent_greeks=False, index_instrument_id=None, beta_weights=None, vega_time_weight_base=None, vol_index_instrument_id=None, vol_beta_weights=None)` |
| `.portfolio_greeks` | `(underlyings=None, venue=None, instrument_id=None, strategy_id=None, side=None, flat_interest_rate=0.0425, …same shock/vol/beta args…, greeks_filter=None, …)` |
| `.cache_futures_spread` / `.get_cached_futures_spread_price` | `(call_instrument_id, put_instrument_id, futures_instrument_id)` / `(underlying_instrument_id)` |
| `.modify_greeks` | `(delta_input, gamma_input, underlying_instrument_id, underlying_price, unshocked_underlying_price, percent_greeks, …)` (not described in the guide) |
| `GreeksData` | no public constructor; `from_delta(instrument_id, delta, multiplier, ts_event=0)`, `to_portfolio_greeks()` |
| `PortfolioGreeks` | `pnl, price, delta, gamma, vega, theta, rho, ts_event, ts_init`; `+` and scalar-left `*` |
| `YieldCurve` | `(curve_name, tenors, interest_rates, ts_event, ts_init)` |
| `Cache.add_yield_curve` | `(yield_curve)` |
| `ParquetDataCatalog.write_option_greeks` / `query_option_greeks` | `(data, start=None, end=None, skip_disjoint_check=False)` / `(identifiers=None, start=None, end=None, where_clause=None)` |

The `0.0425` defaults are library defaults, not a rate recommendation: the
navigator supplies rates/curves.

## Calculator semantics (summary)

From [Local Greeks calculator](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/greeks.md#L148-L352):

- European Black-Scholes for **all** exercise styles; American early exercise
  is not modelled. Inputs per unit of underlying; multiplier carried separately.
- Underlying resolution: `underlying_instrument_id` → same-venue symbol (or a
  cached implied futures spread) → unique cross-venue match (ambiguity errors).
- Prefers `MID`, falls back to `LAST`; index instruments use the index price.
- Strike, premium, and settlement currency must match the underlying price
  currency; inverse/mixed currencies are `UnsupportedConvention`.
- Carry is `r - q` with a dividend yield/curve, otherwise zero. Time is exact,
  365-day basis.
- Non-options return delta 1 (or beta-weighted) and zero other Greeks.
- Python returns `None` for a missing price during warm-up and raises
  `ValueError` for valuation errors; `portfolio_greeks` raises rather than
  returning partial results.
- `greeks_filter` receives values already scaled by multiplier and signed
  quantity; do not scale again.
- `publish_greeks` and `Cache.add_greeks` are **Rust-only**.

Curves: `YieldCurve` per currency code (rates) or per underlying ID (dividends);
one point = flat, else ≥3 strictly increasing tenors. The data engine does not
cache curves: the receiving actor must call `cache.add_yield_curve()`
([Yield curves](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/greeks.md#L419-L457)).
`GreeksData`/`PortfolioGreeks`/`YieldCurve` travel as `CustomData`; see
[custom data](custom_data.md).

## Example: pricing functions and scaling

Executed on the 2.0.0rc11 wheel.

```python
from nautilus_trader.model import (InstrumentId, GreeksData, black_scholes_greeks,
    imply_vol_and_greeks, refine_vol_and_greeks)

r = black_scholes_greeks(100.0, 0.05, 0.0, 0.20, True, 100.0, 0.25)
print(round(r.price, 4), round(r.delta, 4), round(r.vega, 4), round(r.theta, 5))
# 3.9383 0.5135 0.1967 -0.02102
r2 = imply_vol_and_greeks(100.0, 0.05, 0.0, True, 100.0, 0.25, r.price)
r3 = refine_vol_and_greeks(100.0, 0.05, 0.0, True, 100.0, 0.25, r.price, 0.18)
print(round(r2.vol, 6), round(r3.vol, 6))  # 0.200002 0.200001
rho_fixed = black_scholes_greeks(100.0, 0.05, 0.05, 0.20, True, 100.0, 0.25).rho
rho_carry = black_scholes_greeks(100.0, 0.05, 0.05, 0.20, True, 100.0, 0.25, db_dr=1.0).rho
print(round(rho_fixed, 4), round(rho_carry, 4))  # -0.0115 0.1308
try:
    imply_vol_and_greeks(100.0, 0.05, 0.0, True, 100.0, 0.25, 150.0)
except ValueError as e:
    print(e)  # No finite positive implied volatility for the option price
g = GreeksData.from_delta(InstrumentId.from_str("ESM6.XCME"), 1.0, 50.0)
p = 3.0 * g  # PortfolioGreeks: multiplier then quantity
print(p.delta, g.to_portfolio_greeks().delta, (p + p).delta)  # 150.0 50.0 300.0
```

`db_dr` changes rho materially; choose it from the carry model (`b = r - q`
→ `1.0`). Also executed: `GreeksCalculator(Cache(), Clock.new_test())`
constructs; `instrument_greeks` on an unknown ID raised `ValueError: instrument
not found in cache`; `YieldCurve` with two points raised `ValueError`.

Not executed: `instrument_greeks`/`portfolio_greeks` on real options (the Python
`Cache` exposes no `add_instrument`/quote insertion, so this needs a backtest or
live run with cached option and underlying data).

## Doc-vs-wheel notes

- Calculator on a **missing instrument definition** raises `ValueError` in
  Python, distinct from the documented `None` for a missing price.
- `imply_vol` on the round-trip premium returned `0.200002`, not exactly the
  input `0.20`: compare IVs with a tolerance agreed with the navigator.
- `modify_greeks` is public on the wheel but not documented in the guide.

## Questions for the navigator

- Venue Greeks, local Greeks, or both? Which convention is authoritative?
- Which rate/dividend curves (or flat values) and which source feeds them?
- Is European pricing acceptable for American contracts in this use?
- Shocks, beta weighting, percent Greeks, vega time weighting: which, and why?
- Portfolio filters (underlyings, venue, strategy, side) and failure handling
  when one valuation fails?

## Pitfalls

- Comparing venue vega/theta with local per-point/per-day scaling.
- Applying the multiplier twice (`greeks_filter` values, `scalar * greeks_data`).
- Forgetting `cache.add_yield_curve()` after receiving a curve.
- Expecting `Cache.add_greeks` or `publish_greeks` in Python.
- Treating `None` during warm-up as zero exposure.

## Checklist

- [ ] Convention and scaling documented for every Greek consumed.
- [ ] Rates/curves supplied explicitly; library defaults not adopted silently.
- [ ] Underlying resolution path verified for each option (explicit ID preferred).
- [ ] `None` and `ValueError` paths handled.
- [ ] Persistence path chosen: `OptionGreeks` native vs `CustomData`.
