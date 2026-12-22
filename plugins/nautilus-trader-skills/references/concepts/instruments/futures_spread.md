# FuturesSpread

`FuturesSpread` is a venue-listed multi-leg futures strategy (for example, a
calendar or inter-commodity spread) published as one tradable instrument.
Instrument class: `FUTURES_SPREAD`.

## Constructor fields

Python uses `instrument_id` (`id` in Rust). Required: `instrument_id: InstrumentId`,
`raw_symbol: Symbol`, `asset_class: AssetClass`, `underlying: str`,
`strategy_type: str`, `activation_ns/expiration_ns: int`, `currency: Currency`,
`price_precision: int`, `price_increment: Price`, `multiplier/lot_size: Quantity`,
`ts_event/ts_init: int`. Optional/default: `exchange=None`, margin rates `0`,
quantity limits `None` except `min_quantity=1`, price limits `None`,
`tick_scheme=None`, `info=None`. Size is fixed at precision `0`, increment `1`.

## Trading and implementation notes

- The venue's spread is one instrument/order; Nautilus does not infer its legs
  from the symbol. Preserve adapter-provided leg details in `info`.
- Spread prices can be zero or negative; the source describes risk acceptance of
  non-positive prices for this class.
- Activation/expiry, strategy type, multiplier, tick, and currency affect contract
  identity, order validation, fills, and PnL.
- Compare [`FuturesContract`](futures_contract.md) for a single contract and
  [`CryptoFuturesSpread`](crypto_futures_spread.md) for crypto legs.

## Python example

Shortened from the pinned v2 example; not executed.

```python
import pandas as pd
from nautilus_trader.model import AssetClass, Currency, FuturesSpread, InstrumentId, Price, Quantity, Symbol

spread = FuturesSpread(
    instrument_id=InstrumentId.from_str("ESM4-ESU4.GLBX"), raw_symbol=Symbol("ESM4-ESU4"),
    asset_class=AssetClass.INDEX, underlying="ES", strategy_type="EQ",
    activation_ns=pd.Timestamp("2022-06-21", tz="UTC").value,
    expiration_ns=pd.Timestamp("2024-06-21", tz="UTC").value,
    currency=Currency.from_str("USD"), price_precision=2,
    price_increment=Price.from_str("0.01"), multiplier=Quantity.from_int(1),
    lot_size=Quantity.from_int(1), ts_event=0, ts_init=0,
)
```

## Adapters and evidence

Pinned docs list Databento and Interactive Brokers for listed strategies; support
depends on the specific venue spread.

- [Pinned v2 FuturesSpread definition](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/instruments/futures_spread.md)
- [Official website documentation](https://nautilustrader.io/docs/latest/concepts/instruments/futures_spread/) (mutable; user-facing reference)
- Source documentation read; example not executed and Python signatures not introspected.
