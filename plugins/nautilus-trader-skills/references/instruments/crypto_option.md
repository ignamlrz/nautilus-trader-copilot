# CryptoOption

`CryptoOption` models a put/call on a crypto underlying. It has asset class
`CRYPTOCURRENCY` and instrument class `OPTION`.

## Constructor fields

Python uses `instrument_id` (`id` in Rust). Required: `instrument_id: InstrumentId`,
`raw_symbol: Symbol`, `underlying/quote_currency/settlement_currency: Currency`,
`is_inverse: bool`, `option_kind: OptionKind`, `strike_price: Price`,
activation/expiry and event timestamps `int`, `price_precision/size_precision: int`,
`price_increment: Price`, `size_increment: Quantity`.
Defaults: `multiplier/lot_size: Quantity = 1`; quantity/notional/price limits
`None`; margin rates `0`; `tick_scheme=None`, `info=None`.

## Settlement and portfolio notes

- Currency relationships determine linear, inverse, or quanto behavior. Confirm
  settlement and cost conventions from the actual venue spec.
- Option kind, strike, expiry, multiplier, and currency affect payoff and
  portfolio exposure. Precision, increments, limits, and margin affect orders.
- Use [`OptionContract`](option_contract.md) for non-crypto listed options and
  [`CryptoOptionSpread`](crypto_option_spread.md) for venue-listed combinations.

## Python example

Shortened from the pinned v2 example; not executed.

```python
import pandas as pd
from nautilus_trader.model import CryptoOption, Currency, InstrumentId, OptionKind, Price, Quantity, Symbol

put = CryptoOption(
    instrument_id=InstrumentId.from_str("BTC-13JAN23-16000-P.DERIBIT"),
    raw_symbol=Symbol("BTC-13JAN23-16000-P"), underlying=Currency.from_str("BTC"),
    quote_currency=Currency.from_str("USD"), settlement_currency=Currency.from_str("BTC"),
    is_inverse=False, option_kind=OptionKind.PUT, strike_price=Price.from_str("16000.00"),
    activation_ns=pd.Timestamp("2022-12-22", tz="UTC").value,
    expiration_ns=pd.Timestamp("2023-01-13T08:00:00", tz="UTC").value,
    price_precision=2, size_precision=1, price_increment=Price.from_str("0.01"),
    size_increment=Quantity.from_str("0.1"), ts_event=0, ts_init=0,
)
```

## Adapters and evidence

Pinned docs list Bybit, Deribit, OKX, and Tardis for crypto option markets/data.

- [Pinned v2 CryptoOption definition](https://github.com/nautechsystems/nautilus_trader/blob/224ed24dbc1e98f4779a93592a7c7c8e49fafd85/docs/concepts/instruments/crypto_option.md)
- [Official website documentation](https://nautilustrader.io/docs/latest/concepts/instruments/crypto_option/) (mutable; user-facing reference)
- Source documentation read; example not executed and Python signatures not introspected.
