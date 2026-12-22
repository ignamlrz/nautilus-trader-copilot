# OptionContract

`OptionContract` models a listed put or call on a non-crypto underlying,
including equity, index, or futures options. Instrument class: `OPTION`.

## Constructor fields

Python uses `instrument_id` (`id` in Rust). Required: `instrument_id: InstrumentId`,
`raw_symbol: Symbol`, `asset_class: AssetClass`, `underlying: str`,
`option_kind: OptionKind`, `strike_price: Price`,
`strike_currency/quote_currency/settlement_currency: Currency` (these replace
the single rc8 `currency` field), activation/expiry `int`,
`price_precision: int`, `price_increment: Price`,
`multiplier/lot_size: Quantity`, `ts_event/ts_init: int`.
Optional/default: `exchange=None`; new in rc11 with default `None`:
`underlying_instrument_id`, `premium_style`, `exercise_style`,
`settlement_type`; margin rates `0`, quantity limits `None`
except `min_quantity=1`, price limits `None`, `tick_scheme=None`, `info=None`.
Size is fixed at precision `0`, increment `1`.

## Trading and portfolio notes

- The option kind and strike are core payoff identity; expiry, underlying,
  multiplier, and the strike/quote/settlement currencies also affect
  valuation and exposure.
- Trades in whole contracts. Do not infer exercise/settlement details from the
  class alone; set `exercise_style`/`settlement_type` only from the venue's
  contract definition.
- Use [`CryptoOption`](crypto_option.md) when the underlying and settlement are
  crypto currencies; use [`OptionSpread`](option_spread.md) for a venue combo.

## Python example

Shortened from the pinned v2 example; executed on the `2.0.0rc11` wheel.

```python
import pandas as pd
from nautilus_trader.model import AssetClass, Currency, InstrumentId, OptionContract, OptionKind, Price, Quantity, Symbol

USD = Currency.from_str("USD")
call = OptionContract(
    instrument_id=InstrumentId.from_str("AAPL211217C00150000.OPRA"),
    raw_symbol=Symbol("AAPL211217C00150000"), asset_class=AssetClass.EQUITY,
    underlying="AAPL", option_kind=OptionKind.CALL, strike_price=Price.from_str("150.00"),
    strike_currency=USD, quote_currency=USD, settlement_currency=USD,
    activation_ns=pd.Timestamp("2021-09-17", tz="UTC").value,
    expiration_ns=pd.Timestamp("2021-12-17", tz="UTC").value, price_precision=2,
    price_increment=Price.from_str("0.01"), multiplier=Quantity.from_int(100),
    lot_size=Quantity.from_int(1), ts_event=0, ts_init=0,
)
```

## Adapters and evidence

Pinned docs list Databento and Interactive Brokers for listed options.

- [Pinned v2 OptionContract definition](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/instruments/option_contract.md)
- [Official website documentation](https://nautilustrader.io/docs/latest/concepts/instruments/option_contract/) (mutable; user-facing reference)
- Source documentation read; constructor signature introspected and example executed on the rc11 wheel.
