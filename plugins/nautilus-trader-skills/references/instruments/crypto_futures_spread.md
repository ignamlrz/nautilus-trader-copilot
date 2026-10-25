# CryptoFuturesSpread

`CryptoFuturesSpread` represents a crypto-futures strategy published by a venue
as one market. It has instrument class `FUTURES_SPREAD` and asset class
`CRYPTOCURRENCY`.

## Constructor fields

Python uses `instrument_id` (`id` in Rust). Required: `instrument_id: InstrumentId`,
`raw_symbol: Symbol`, `underlying/quote_currency/settlement_currency: Currency`,
`is_inverse: bool`, `strategy_type: str`, activation/expiry and event timestamps
`int`, `price_precision/size_precision: int`, `price_increment: Price`,
`size_increment: Quantity`.
Defaults: `multiplier/lot_size: Quantity = 1`; quantity/notional/price limits
`None`; margin rates `0`; `tick_scheme=None`, `info=None`.

## Settlement and execution notes

- Currency choices determine linear, inverse, or quanto behavior. Do not infer
  settlement or cost currency from a symbol; verify the venue's contract spec.
- The spread is one published instrument, not a locally assembled set of legs.
  Use `info` for venue leg details only when the adapter supplies them.
- Spread prices can be zero or negative; inverse spreads are an exception to the
  documented non-positive-price acceptance. Check class-specific risk behavior.
- Compare [`CryptoFuture`](crypto_future.md) for one dated leg and
  [`CryptoOptionSpread`](crypto_option_spread.md) for option strategies.

## Python example

Shortened from the pinned v2 example; not executed.

```python
import pandas as pd
from nautilus_trader.model import CryptoFuturesSpread, Currency, InstrumentId, Price, Quantity, Symbol

spread = CryptoFuturesSpread(
    instrument_id=InstrumentId.from_str("BTC-FS-19MAY26_PERP.DERIBIT"),
    raw_symbol=Symbol("BTC-FS-19MAY26_PERP"), underlying=Currency.from_str("BTC"),
    quote_currency=Currency.from_str("USD"), settlement_currency=Currency.from_str("BTC"),
    is_inverse=False, strategy_type="FS",
    activation_ns=pd.Timestamp("2026-05-12", tz="UTC").value,
    expiration_ns=pd.Timestamp("2026-05-19T08:00:00", tz="UTC").value,
    price_precision=1, size_precision=0, price_increment=Price.from_str("0.5"),
    size_increment=Quantity.from_int(1), ts_event=0, ts_init=0,
)
```

## Adapters and evidence

Pinned docs list Deribit and OKX for crypto futures combos/spreads.

- [Pinned v2 CryptoFuturesSpread definition](https://github.com/nautechsystems/nautilus_trader/blob/224ed24dbc1e98f4779a93592a7c7c8e49fafd85/docs/concepts/instruments/crypto_futures_spread.md)
- [Official website documentation](https://nautilustrader.io/docs/latest/concepts/instruments/crypto_futures_spread/) (mutable; user-facing reference)
- Source documentation read; example not executed and Python signatures not introspected.
