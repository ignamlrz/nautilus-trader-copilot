# Commodity

`Commodity` models a spot physical-asset market and uses instrument class
`SPOT`. It is distinct from a dated commodity future.

## Constructor fields

Python uses `instrument_id` (`id` in Rust). Required: `instrument_id: InstrumentId`,
`raw_symbol: Symbol`, `asset_class: AssetClass`, `quote_currency: Currency`,
`price_precision/size_precision: int`, `price_increment: Price`,
`size_increment: Quantity`, `ts_event/ts_init: int`.
Defaults: `lot_size: Quantity | None = None`,
`max_quantity/min_quantity: Quantity | None = None`,
`max_notional/min_notional: Money | None = None`,
`max_price/min_price: Price | None = None`,
`margin_init/margin_maint: Decimal | None = 0`, `tick_scheme: str | None = None`,
`info: dict | None = None`.

## Trading and implementation notes

- May accept negative prices; it is not inverse and uses quote currency as cost
  currency. It has no activation/expiry, strike, option kind, or settlement field.
- Set the venue's asset class, currency, precision, increments, and limits
  accurately; they affect data, order validation, fills, and accounting.
- Use [`FuturesContract`](futures_contract.md) for a dated exchange-traded contract.

## Python example

Shortened from the documented v2 constructor shape; not executed.

```python
from nautilus_trader.model import AssetClass, Commodity, Currency, InstrumentId, Price, Quantity, Symbol

metal = Commodity(
    instrument_id=InstrumentId.from_str("GOLD.COMEX"), raw_symbol=Symbol("GOLD"),
    asset_class=AssetClass.COMMODITY, quote_currency=Currency.from_str("USD"),
    price_precision=2, size_precision=0, price_increment=Price.from_str("0.01"),
    size_increment=Quantity.from_int(1), ts_event=0, ts_init=0,
)
```

## Adapters and evidence

Pinned docs identify Interactive Brokers for spot commodity definitions; this
does not guarantee support for every market.

- [Pinned v2 Commodity definition](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/instruments/commodity.md)
- [Official website documentation](https://nautilustrader.io/docs/latest/concepts/instruments/commodity/) (mutable; user-facing reference)
- Source documentation read; example not executed and Python signatures not introspected.
