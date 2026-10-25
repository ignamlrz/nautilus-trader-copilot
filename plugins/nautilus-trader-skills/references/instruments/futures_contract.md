# FuturesContract

`FuturesContract` models an exchange-traded future with a defined underlying,
activation and expiration, currency, multiplier, and lot size. Class: `FUTURE`.

## Constructor fields

Python uses `instrument_id` (`id` in Rust). Required: `instrument_id: InstrumentId`,
`raw_symbol: Symbol`, `asset_class: AssetClass`, `underlying: str`,
`activation_ns/expiration_ns: int`, `currency: Currency`, `price_precision: int`,
`price_increment: Price`, `multiplier/lot_size: Quantity`, `ts_event/ts_init: int`.
Optional/default: `exchange: str | None = None`, margin rates `0`, quantity limits
`None` except `min_quantity=1`, price limits `None`, `tick_scheme=None`, `info=None`.
Size is fixed at precision `0` and increment `1`.

## Trading and implementation notes

- Not inverse; cost, quote, and settlement currency use `currency`. Prices may be
  zero or negative. Orders use whole contracts.
- Activation and expiry are contract identity, not descriptive metadata; use the
  actual contract month and venue, not a continuous-series symbol.
- For crypto futures with separate underlying, quote, and settlement currencies,
  use [`CryptoFuture`](crypto_future.md). For continuous series, see the pinned
  [continuous-futures guide](https://github.com/nautechsystems/nautilus_trader/blob/224ed24dbc1e98f4779a93592a7c7c8e49fafd85/docs/concepts/continuous_futures.md).
- Identity, tick, multiplier, margins, and limits affect fills, positions, and
  notional calculations.

## Python example

Shortened from the pinned v2 example; not executed.

```python
import pandas as pd
from nautilus_trader.model import AssetClass, Currency, FuturesContract, InstrumentId, Price, Quantity, Symbol

future = FuturesContract(
    instrument_id=InstrumentId.from_str("ESZ21.GLBX"), raw_symbol=Symbol("ESZ21"),
    asset_class=AssetClass.INDEX, underlying="ES",
    activation_ns=pd.Timestamp("2021-09-10", tz="UTC").value,
    expiration_ns=pd.Timestamp("2021-12-17", tz="UTC").value,
    currency=Currency.from_str("USD"), price_precision=2,
    price_increment=Price.from_str("0.25"), multiplier=Quantity.from_int(1),
    lot_size=Quantity.from_int(1), ts_event=0, ts_init=0,
)
```

## Adapters and evidence

Pinned docs list Databento and Interactive Brokers. Check the selected integration
for exact contracts and reference-data behavior.

- [Pinned v2 FuturesContract definition](https://github.com/nautechsystems/nautilus_trader/blob/224ed24dbc1e98f4779a93592a7c7c8e49fafd85/docs/concepts/instruments/futures_contract.md)
- [Official website documentation](https://nautilustrader.io/docs/latest/concepts/instruments/futures_contract/) (mutable; user-facing reference)
- Source documentation read; example not executed and Python signatures not introspected.
