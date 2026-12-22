# Equity

`Equity` models a listed cash share, ETF, or similar security. It has `SPOT`
instrument class and `EQUITY` asset class. Use it for the cash market, not a
CFD or derivative that references the share.

## Constructor fields

Python uses `instrument_id` (`id` in Rust). Required: `instrument_id: InstrumentId`,
`raw_symbol: Symbol`, `currency: Currency`, `price_precision: int`,
`price_increment: Price`, `ts_event: int`, `ts_init: int`.
Optional/default: `lot_size: Quantity | None = None`, `isin: str | None = None`,
`max_quantity/min_quantity: Quantity | None = None`,
`max_price/min_price: Price | None = None`, `margin_init/margin_maint:
Decimal | None = 0`, `tick_scheme: str | None = None`, `info: dict | None = None`.
The type fixes `size_precision=0`, `size_increment=1`, and `multiplier=1`.

## Trading and implementation notes

- The model represents whole-share quantities; fractional-share precision is not
  supported and risk validation rejects quantities with more decimal places.
- The venue definition must supply the actual currency, price precision, tick,
  board lot, and optional limits. Those values affect quote handling, orders,
  fills, positions, and accounting.
- No expiry, base currency, strike, or option kind is modeled.
- Use [`Cfd`](cfd.md) for a contract for difference or
  [`OptionContract`](option_contract.md) for an option on the share.

## Python example

Shortened from the documented v2 constructor shape; not executed.

```python
from nautilus_trader.model import Currency, Equity, InstrumentId, Price, Symbol

share = Equity(
    instrument_id=InstrumentId.from_str("XYZ.XNAS"), raw_symbol=Symbol("XYZ"),
    currency=Currency.from_str("USD"), price_precision=2,
    price_increment=Price.from_str("0.01"), ts_event=0, ts_init=0,
)
```

## Adapters and evidence

Pinned docs list Databento and Interactive Brokers; this is not a complete
support matrix. Read the selected adapter guide before relying on a market.

- [Pinned v2 Equity definition](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/instruments/equity.md)
- [Official website documentation](https://nautilustrader.io/docs/latest/concepts/instruments/equity/) (mutable; user-facing reference)
- Source documentation read; example not executed and Python signatures not introspected.
