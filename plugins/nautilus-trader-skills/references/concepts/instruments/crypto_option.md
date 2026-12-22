# CryptoOption

`CryptoOption` models a put/call on a crypto underlying. It has asset class
`CRYPTOCURRENCY` and instrument class `OPTION`.

## Constructor fields

Python uses `instrument_id` (`id` in Rust). Required: `instrument_id: InstrumentId`,
`raw_symbol: Symbol`, `underlying: Currency`, `option_kind: OptionKind`,
`strike_price: Price`, `strike_currency/quote_currency/settlement_currency: Currency`,
`is_inverse: bool`, activation/expiry and event timestamps `int`,
`price_precision/size_precision: int`, `price_increment: Price`,
`size_increment: Quantity`.
Optional (new in rc11, default `None`): `underlying_instrument_id: InstrumentId`,
`premium_style: OptionPremiumStyle`, `exercise_style: ExerciseStyle`,
`settlement_type: SettlementType`.
Defaults: `multiplier/lot_size: Quantity = 1`; quantity/notional/price limits
`None`; margin rates `0`; `tick_scheme=None`, `info=None`.

## Settlement and portfolio notes

- `strike_currency` denominates the strike; `quote_currency` quotes the
  premium; `settlement_currency` settles PnL and fees. Currency relationships
  determine linear, inverse, or quanto behavior. Confirm settlement and cost
  conventions from the actual venue spec.
- Option kind, strike, expiry, multiplier, and currency affect payoff and
  portfolio exposure. Precision, increments, limits, and margin affect orders.
  Do not set premium, exercise, or settlement style without the venue spec.
- Use [`OptionContract`](option_contract.md) for non-crypto listed options and
  [`CryptoOptionSpread`](crypto_option_spread.md) for venue-listed combinations.

## Python example

Shortened from the pinned v2 example; executed on the `2.0.0rc11` wheel.

```python
import pandas as pd
from nautilus_trader.model import CryptoOption, Currency, InstrumentId, OptionKind, Price, Quantity, Symbol

BTC, USD = Currency.from_str("BTC"), Currency.from_str("USD")
put = CryptoOption(
    instrument_id=InstrumentId.from_str("BTC-13JAN23-16000-P.DERIBIT"),
    raw_symbol=Symbol("BTC-13JAN23-16000-P"), underlying=BTC,
    option_kind=OptionKind.PUT, strike_price=Price.from_str("16000.00"),
    strike_currency=USD, quote_currency=BTC, settlement_currency=BTC, is_inverse=True,
    activation_ns=pd.Timestamp("2022-12-22", tz="UTC").value,
    expiration_ns=pd.Timestamp("2023-01-13T08:00:00", tz="UTC").value,
    price_precision=4, size_precision=1, price_increment=Price.from_str("0.0001"),
    size_increment=Quantity.from_str("0.1"), ts_event=0, ts_init=0,
)
```

## Adapters and evidence

Pinned docs list Bybit, Deribit, OKX, and Tardis for crypto option markets/data.

- [Pinned v2 CryptoOption definition](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/instruments/crypto_option.md)
- [Official website documentation](https://nautilustrader.io/docs/latest/concepts/instruments/crypto_option/) (mutable; user-facing reference)
- Source documentation read; constructor signature introspected and example executed on the rc11 wheel.
