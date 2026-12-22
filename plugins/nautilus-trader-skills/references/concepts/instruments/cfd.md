# Cfd

`Cfd` represents a contract for difference whose price tracks an underlying
without transferring ownership of it. It has instrument class `CFD`; venue terms
define its quote currency, sizing, limits, and margin.

## Constructor fields

Python uses `instrument_id` (`id` in Rust). Required: `instrument_id: InstrumentId`,
`raw_symbol: Symbol`, `asset_class: AssetClass`, `quote_currency: Currency`,
`price_precision/size_precision: int`, `price_increment: Price`,
`size_increment: Quantity`, `ts_event/ts_init: int`.
Optional/default: `base_currency: Currency | None = None`,
`lot_size: Quantity | None = None`, quantity/notional/price limits default `None`,
`margin_init/margin_maint: Decimal | None = 0`, `tick_scheme: str | None = None`,
`info: dict | None = None`.

## Trading and implementation notes

- It is not inverse and uses multiplier `1`; it has no activation/expiry time,
  strike, or option kind.
- Do not substitute an equity, currency-pair, or commodity cash type merely
  because both instruments reference the same underlying. The CFD is a distinct
  venue contract and changes sizing, margin, and accounting semantics.
- Match asset class, currencies, precision, increments, and venue limits exactly.

## Python example

Shortened from the pinned v2 example; not executed.

```python
from decimal import Decimal
from nautilus_trader.model import AssetClass, Cfd, Currency, InstrumentId, Price, Quantity, Symbol

cfd = Cfd(
    instrument_id=InstrumentId.from_str("AUDUSD.OANDA"), raw_symbol=Symbol("AUD/USD"),
    asset_class=AssetClass.FX, base_currency=Currency.from_str("AUD"),
    quote_currency=Currency.from_str("USD"), price_precision=5,
    price_increment=Price.from_str("0.00001"), size_precision=0,
    size_increment=Quantity.from_int(1), ts_event=0, ts_init=0,
    margin_init=Decimal("0.03"), margin_maint=Decimal("0.03"),
)
```

## Adapters and evidence

Pinned docs list Interactive Brokers. Compare [`CurrencyPair`](currency_pair.md)
for cash FX/crypto spot and [`Commodity`](commodity.md) for commodity spot.

- [Pinned v2 Cfd definition](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/instruments/cfd.md)
- [Official website documentation](https://nautilustrader.io/docs/latest/concepts/instruments/cfd/) (mutable; user-facing reference)
- Source documentation read; example not executed and Python signatures not introspected.
