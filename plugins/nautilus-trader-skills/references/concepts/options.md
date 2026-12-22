# Options: instruments, series, chains, and simulation

Source:
[options.md](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/options.md),
the model stubs for [`OptionChainSlice`](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/model/__init__.pyi#L3827-L3855),
[`OptionSeriesId`](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/model/__init__.pyi#L4052-L4085)
and [`StrikeRange`](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/model/__init__.pyi#L7181-L7193),
and the [DataActor option subscriptions](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/common/__init__.pyi#L729-L754).
For a mutable overview, see the current
[Options documentation](https://nautilustrader.io/docs/latest/concepts/options/);
the pinned revision above remains authoritative for this reference.
Evidence level: **source read**, with the signatures below **introspected on
the `2.0.0rc11` wheel** and the identifier/selection example executed on that
wheel; no chain subscription, settlement, spread execution, or upstream test
was run ([provenance](../provenance.md), [validation](../validation.md)).
Greeks computation and `OptionGreeks` fields: [greeks](greeks.md).

## Instrument types

Constructor fields live in the instrument sheets; do not repeat them here.

| Type | Sheet | Greeks-relevant metadata |
| --- | --- | --- |
| `OptionContract` | [option_contract](instruments/option_contract.md) | strike, kind, expiry, underlying, multiplier |
| `CryptoOption` | [crypto_option](instruments/crypto_option.md) | as above, plus inverse/quanto terms |
| `OptionSpread` | [option_spread](instruments/option_spread.md) | underlying, expiry, venue `strategy_type`; no strike/kind |
| `CryptoOptionSpread` | [crypto_option_spread](instruments/crypto_option_spread.md) | plus `is_inverse`, `settlement_currency` |
| `BinaryOption` | [binary_option](instruments/binary_option.md) | expiry, outcome; no strike/kind/underlying |

Vanilla types require `strike_currency`, `quote_currency` (premium), and
`settlement_currency` (e.g. Deribit inverse BTC: USD strike, BTC premium and
settlement). Optional fields: `underlying_instrument_id` (actual underlying,
used by the Greeks calculator and simulated settlement), `premium_style`
(`OptionPremiumStyle.UPFRONT | FUTURES_STYLE`; `None` = upfront),
`exercise_style` (`AMERICAN | EUROPEAN | BERMUDAN`), `settlement_type`
(`CASH | PHYSICAL`); `None` means unknown. Adapters fill these differently
(IB leaves exercise/settlement `None`; Deribit sets only `EUROPEAN`; Derive, OKX,
Bybit set `EUROPEAN`/`CASH`; Tardis and Databento map from source)
([Option instrument types](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/options.md#L7-L110)).
Stored definitions lacking `strike_currency` must be recovered from the venue;
upgrades need data rewrites.

## Simulation (backtest) semantics

Summarized from
[Simulated premium … spread execution](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/options.md#L112-L217);
details in [backtesting](backtesting/index.md).

- **Futures-style premium**: margin account in settlement currency; supply each
  clearing price as `InstrumentClose` type `SETTLEMENT`, after same-timestamp fills.
- **Expiry**: the simulator exercises at expiry for every exercise style. It
  needs `underlying_instrument_id`, `settlement_type`, the underlying loaded
  under its exact ID (quote currency = strike currency) and trade ticks or index
  prices. Missing input leaves positions open and retries later; currency
  mismatch is terminal.
- **Cash** uses a supplied `CONTRACT_EXPIRED` price or intrinsic value;
  **physical** delivers the underlying at strike to the option's account.
- **Spreads**: IDs from `new_generic_spread_id` (venue-native IDs without legs
  cannot execute); cache each leg and its quote; keep
  `liquidity_consumption=False`; leg fills arrive before the parent fill.
  Cash-account spreads can open shorts and errors can leave inconsistent state.

## Series, chains, and selection

- `OptionSeriesId(venue, underlying, settlement_currency, expiration_ns,
  underlying_instrument_id=None)`; the reference ID participates in equality
  and defaults to `<UNDERLYING>.<VENUE>`. Local chain discovery/ATM bootstrap
  require that **derived** reference.
- `subscribe_option_chain` aggregates quotes and venue Greeks across strikes into
  `OptionChainSlice` (keep-latest per instrument). Dynamic ranges wait for ATM
  from `OptionGreeks.underlying_price` or an HTTP reference price (30 s timeout).
- Repeated subscribe from the same actor keeps the **first** configuration;
  unsubscribe before changing it. Shared feeds keep the first `params`.
- `StrikeRange`: `fixed`, `atm_relative`, `atm_percent` (finite ≥0), `delta`
  (target/tolerance in [0, 1]); delta uses venue Greeks and falls back to ATM ±5.
- Convention: `params={"greeks_convention": "PRICE_ADJUSTED"}`; default/both =
  Black-Scholes. Missing convention → legs with `greeks=None`.
- `snapshot_interval_ms=None` is raw mode; `0` raises `ValueError`.
- Streamed `Close`/`NotAvailableForTrading` statuses and series expiry retire
  contracts for all owners.

## Python API surface (introspected on the wheel)

| Member | Signature |
| --- | --- |
| `subscribe_option_greeks` / `unsubscribe_option_greeks` | `(instrument_id, client_id=None, params=None)` |
| `subscribe_option_chain` | `(series_id, strike_range, snapshot_interval_ms=None, client_id=None, params=None)` |
| `unsubscribe_option_chain` | `(series_id, client_id=None)` |
| `on_option_greeks` / `on_option_chain` | `(greeks)` / `(slice)` |
| `OptionSeriesId.from_expiry` | `(venue, underlying, settlement_currency, date_str, underlying_instrument_id=None)`; `from_str(value)` |
| `StrikeRange` | `fixed(strikes)`, `atm_relative(strikes_above, strikes_below)`, `atm_percent(pct)`, `delta(target, tolerance)`, `kind` |
| `OptionChainSlice` | `(series_id, atm_strike=None, ts_event=0, ts_init=0)`; `strikes()`, `strike_count()`, `call_count()`, `put_count()`, `get_call/get_put(strike)`, `get_call_greeks/get_put_greeks`, `get_call_quote/get_put_quote`, `is_empty()` |
| `OptionStrikeData` | `(quote, greeks=None)` |
| `new_generic_spread_id` | `(instrument_ratios)` |
| `CappedOptionFeeModel` (`nautilus_trader.execution`) | `(maker_rate, taker_rate, cap_rate=None, overrides=None)` |
| `TieredNotionalOptionFeeModel` | `(maker_rate, taker_rate, overrides=None)` |

`OptionSideFilter` exists in Python but no chain API accepts it;
`compute_option_instrument_id` and `StrikeSearchProfile` are **Rust-only**.

## Example: series IDs, ranges, Greeks object

Executed on the 2.0.0rc11 wheel.

```python
from nautilus_trader.model import (GreeksConvention, InstrumentId, OptionChainSlice, OptionGreeks,
    OptionSeriesId, StrikeRange, new_generic_spread_id)

derived = OptionSeriesId.from_expiry("DERIBIT", "BTC", "USDC", "2026-03-20")
other = OptionSeriesId.from_expiry(
    "DERIBIT", "BTC", "USDC", "2026-03-20", InstrumentId.from_str("BTCUSDT.BINANCE"))
print(derived, derived.underlying_instrument_id)  # DERIBIT:BTC:USDC:2026-03-20T00:00:00Z BTC.DERIBIT
print(other, derived == other, OptionSeriesId.from_str(str(other)) == other)
# DERIBIT:BTC:BTCUSDT.BINANCE:USDC:2026-03-20T00:00:00Z False True
for make in (lambda: StrikeRange.atm_relative(5, 5), lambda: StrikeRange.delta(0.25, 0.05),
             lambda: StrikeRange.atm_percent(-0.1), lambda: StrikeRange.delta(1.5, 0.05)):
    try:
        print(make().kind)  # AtmRelative, Delta
    except ValueError as e:
        print("ValueError", e)  # invalid f64 for 'pct' ... / target must be finite and in [0, 1]
iid = InstrumentId.from_str("BTC-20MAR26-100000-C.DERIBIT")
g = OptionGreeks(iid, delta=0.25, gamma=0.0001, vega=12.0, theta=-30.0, underlying_price=95000.0)
print(g.convention == GreeksConvention.BLACK_SCHOLES, g.rho, g.mark_iv)  # True 0.0 None
print(OptionChainSlice(derived).is_empty())  # True
legs = [(iid, 1), (InstrumentId.from_str("BTC-20MAR26-110000-C.DERIBIT"), -1)]
print(new_generic_spread_id(legs))
# (1)BTC-20MAR26-100000-C___((1))BTC-20MAR26-110000-C.DERIBIT
```

Values are illustrative. Not executed: `subscribe_option_chain` and the
`BacktestDataConfig` setup (need a registered actor, a catalog with option
`QuoteTick` + `OptionGreeks` + instruments, or a venue). The imports
`BacktestDataConfig`, `DataCatalogConfig`, `NautilusDataType.OptionGreeks`, and
`BacktestVenueConfig(fee_model=…)` were verified on the wheel.

## Doc-vs-wheel notes

- The guide's `premium_style` enum is exported as `OptionPremiumStyle`.
- Option fee models must be set explicitly; the venue name selects nothing.
  Rates in the guide are illustrations, not fee policy.

## Questions for the navigator

- Which option types, venues, and adapters? Are exercise/settlement fields
  trustworthy from that adapter, or must they be set?
- Per-instrument Greeks or chains? Which range, convention, and interval?
- Backtest: which catalog data (quotes, `OptionGreeks`, underlying, settlement
  prices) exists, and which fee model and rates apply?
- Expiry handling: cash or physical, and which account receives delivery?
- Spreads: generic IDs available, and cash vs margin account?

## Pitfalls

- Using a non-derived series reference for local chains.
- Re-subscribing to change a chain without unsubscribing first.
- `snapshot_interval_ms=0` instead of `None` for raw mode.
- Missing `underlying_instrument_id`/`settlement_type` in backtests: positions
  never settle.
- Trusting delta selection when the venue lacks the chosen convention.
- Assuming a default option fee model.

## Checklist

- [ ] Instrument currency terms and contract fields verified per adapter.
- [ ] Series ID reference, strike range, convention, interval agreed.
- [ ] Backtest catalog has quotes, Greeks, instruments, and underlying data.
- [ ] Fee model and settlement inputs set explicitly by the navigator.
- [ ] Spread legs and quotes cached before spread orders.
