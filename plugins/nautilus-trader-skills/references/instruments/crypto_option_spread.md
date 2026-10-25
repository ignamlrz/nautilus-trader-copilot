# CryptoOptionSpread

`CryptoOptionSpread` is an exchange-defined crypto option strategy published as
one instrument. Instrument class: `OPTION_SPREAD`; asset class:
`CRYPTOCURRENCY`.

## Constructor fields

Python uses `instrument_id` (`id` in Rust). Required: `instrument_id: InstrumentId`,
`raw_symbol: Symbol`, `underlying/quote_currency/settlement_currency: Currency`,
`is_inverse: bool`, `strategy_type: str`, activation/expiry and event timestamps
`int`, price/size precision `int`, `price_increment: Price`, `size_increment: Quantity`.
Defaults: `multiplier/lot_size: Quantity = 1`; quantity/notional/price limits `None`;
margin rates `0`; `tick_scheme=None`, `info=None`.

## Settlement and execution notes

- Venue currency terms determine linear, inverse, or quanto behavior.
- The venue-published combination is one instrument; preserve leg details in
  `info` only when provided by the adapter.
- The source documents non-positive spread prices as accepted for this class.
  Confirm inverse/venue-specific constraints before relying on that behavior.
- Compare [`CryptoOption`](crypto_option.md) for one option and
  [`OptionSpread`](option_spread.md) for a non-crypto venue strategy.

## Python example

Shortened from the pinned v2 example; not executed.

```python
import pandas as pd
from nautilus_trader.model import CryptoOptionSpread, Currency, InstrumentId, Price, Quantity, Symbol

spread = CryptoOptionSpread(
    instrument_id=InstrumentId.from_str("BTC-CS-19MAY26-70000_75000.DERIBIT"),
    raw_symbol=Symbol("BTC-CS-19MAY26-70000_75000"), underlying=Currency.from_str("BTC"),
    quote_currency=Currency.from_str("USD"), settlement_currency=Currency.from_str("BTC"),
    is_inverse=False, strategy_type="CS",
    activation_ns=pd.Timestamp("2026-05-12", tz="UTC").value,
    expiration_ns=pd.Timestamp("2026-05-19T08:00:00", tz="UTC").value,
    price_precision=4, size_precision=1, price_increment=Price.from_str("0.0001"),
    size_increment=Quantity.from_str("0.1"), ts_event=0, ts_init=0,
)
```

## Adapters and evidence

Pinned docs list Deribit and OKX for crypto option combos/spreads.

- [Pinned v2 CryptoOptionSpread definition](https://github.com/nautechsystems/nautilus_trader/blob/224ed24dbc1e98f4779a93592a7c7c8e49fafd85/docs/concepts/instruments/crypto_option_spread.md)
- [Official website documentation](https://nautilustrader.io/docs/latest/concepts/instruments/crypto_option_spread/) (mutable; user-facing reference)
- Source documentation read; example not executed and Python signatures not introspected.
