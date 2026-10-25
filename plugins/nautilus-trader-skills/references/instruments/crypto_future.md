# CryptoFuture

`CryptoFuture` represents a dated crypto futures contract. Its underlying,
quote, and settlement currencies can differ; class: `FUTURE`, asset class:
`CRYPTOCURRENCY`.

## Constructor fields

Python uses `instrument_id` (`id` in Rust). Required: `instrument_id: InstrumentId`,
`raw_symbol: Symbol`, `underlying/quote_currency/settlement_currency: Currency`,
`is_inverse: bool`, activation/expiry and event timestamps `int`,
`price_precision/size_precision: int`, `price_increment: Price`,
`size_increment: Quantity`.
Defaults: `multiplier/lot_size: Quantity = 1`; quantity/notional/price limits
`None`; margin rates `0`; `tick_scheme=None`, `info=None`.

## Settlement and execution notes

- Linear contracts typically settle in quote currency; inverse contracts
  typically settle in underlying; quanto contracts settle in a third currency.
  Confirm the actual venue convention rather than inferring it from the symbol.
- Prices may be zero or negative except for inverse futures. Expiry is required;
  use [`CryptoPerpetual`](crypto_perpetual.md) if the contract has no expiry.
- Currency mapping, inverse flag, multiplier, precision, increments, and venue
  limits determine notional, cost/settlement behavior, order checks, and PnL.

## Python example

Shortened from the pinned v2 example; not executed.

```python
import pandas as pd
from nautilus_trader.model import CryptoFuture, Currency, InstrumentId, Price, Quantity, Symbol

future = CryptoFuture(
    instrument_id=InstrumentId.from_str("BTCUSDT-240329.BINANCE"),
    raw_symbol=Symbol("BTCUSDT-240329"), underlying=Currency.from_str("BTC"),
    quote_currency=Currency.from_str("USDT"), settlement_currency=Currency.from_str("USDT"),
    is_inverse=False, activation_ns=pd.Timestamp("2024-01-08", tz="UTC").value,
    expiration_ns=pd.Timestamp("2024-03-29", tz="UTC").value,
    price_precision=2, size_precision=6, price_increment=Price.from_str("0.01"),
    size_increment=Quantity.from_str("0.000001"), ts_event=0, ts_init=0,
)
```

## Adapters and evidence

Pinned docs list Bybit, Deribit, OKX, and Tardis. Check the integration guide for
the exact contract and settlement model.

- [Pinned v2 CryptoFuture definition](https://github.com/nautechsystems/nautilus_trader/blob/224ed24dbc1e98f4779a93592a7c7c8e49fafd85/docs/concepts/instruments/crypto_future.md)
- [Official website documentation](https://nautilustrader.io/docs/latest/concepts/instruments/crypto_future/) (mutable; user-facing reference)
- Source documentation read; example not executed and Python signatures not introspected.
