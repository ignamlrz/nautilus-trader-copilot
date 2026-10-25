# OptionSpread

`OptionSpread` represents a venue-defined multi-leg option strategy exposed as
one instrument, with its own symbol, price grid, expiry, and execution rules.
Instrument class: `OPTION_SPREAD`.

## Constructor fields

Python uses `instrument_id` (`id` in Rust). Required: `instrument_id: InstrumentId`,
`raw_symbol: Symbol`, `asset_class: AssetClass`, `underlying: str`,
`strategy_type: str`, activation/expiry `int`, `currency: Currency`,
`price_precision: int`, `price_increment: Price`, `multiplier/lot_size: Quantity`,
`ts_event/ts_init: int`. Optional/default: `exchange=None`, margin rates `0`,
quantity limits `None` except `min_quantity=1`, price limits `None`,
`tick_scheme=None`, `info=None`. Size is fixed at precision `0`, increment `1`.

## Trading and portfolio notes

- It is one venue-tradable spread instrument; Nautilus does not derive its legs
  from its name. Preserve leg metadata in `info` when the adapter supplies it.
- Prices may be zero or negative; the pinned docs describe non-positive price
  acceptance for this class. Confirm execution constraints with the venue.
- Strategy type, underlying, expiry, multiplier, and tick affect order identity,
  fills, and exposure. Use [`OptionContract`](option_contract.md) for one leg or
  [`CryptoOptionSpread`](crypto_option_spread.md) for crypto combos.

## Python example

Shortened from the pinned v2 example; not executed.

```python
import pandas as pd
from nautilus_trader.model import AssetClass, Currency, InstrumentId, OptionSpread, Price, Quantity, Symbol

spread = OptionSpread(
    instrument_id=InstrumentId.from_str("UD:U$: GN 2534559.GLBX"),
    raw_symbol=Symbol("UD:U$: GN 2534559"), asset_class=AssetClass.FX,
    underlying="SR3", strategy_type="GN",
    activation_ns=pd.Timestamp("2023-11-06T20:54:07", tz="UTC").value,
    expiration_ns=pd.Timestamp("2024-02-23T22:59:00", tz="UTC").value,
    currency=Currency.from_str("USD"), price_precision=2,
    price_increment=Price.from_str("0.01"), multiplier=Quantity.from_int(1),
    lot_size=Quantity.from_int(1), ts_event=0, ts_init=0,
)
```

## Adapters and evidence

Pinned docs list Databento and Interactive Brokers for listed option strategies.

- [Pinned v2 OptionSpread definition](https://github.com/nautechsystems/nautilus_trader/blob/224ed24dbc1e98f4779a93592a7c7c8e49fafd85/docs/concepts/instruments/option_spread.md)
- [Official website documentation](https://nautilustrader.io/docs/latest/concepts/instruments/option_spread/) (mutable; user-facing reference)
- Source documentation read; example not executed and Python signatures not introspected.
