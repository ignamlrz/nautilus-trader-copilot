# TokenizedAsset

`TokenizedAsset` represents a spot-like venue token whose economic reference is
another asset, for example a tokenized security. It uses instrument class `SPOT`.

## Constructor fields

Python uses `instrument_id` (`id` in Rust). Required: `instrument_id: InstrumentId`,
`raw_symbol: Symbol`, `asset_class: AssetClass`, `base_currency/quote_currency:
Currency`, `price_precision/size_precision: int`, `price_increment: Price`,
`size_increment: Quantity`, `ts_event/ts_init: int`.
Optional/default: `isin: str | None = None`, `multiplier: Quantity = 1`,
`lot_size: Quantity | None = None`, quantity/notional/price limits default `None`,
`margin_init/margin_maint: Decimal | None = 0`, `tick_scheme: str | None = None`,
`info: dict | None = None`.

## Trading and implementation notes

- It is not inverse; cost currency is quote currency. It has no activation/expiry,
  strike, or option kind.
- `isin` may identify a referenced listed security, but token identity and venue
  metadata remain separate from the underlying security's definition.
- Precision, increments, optional limits, and currency mapping affect orders,
  fills, and accounting. Do not assume they match the referenced asset.
- Compare [`Equity`](equity.md) for a listed share and
  [`CurrencyPair`](currency_pair.md) for an ordinary spot pair.

## Python example

Shortened from the pinned v2 example; not executed.

```python
from nautilus_trader.model import AssetClass, Currency, InstrumentId, Price, Quantity, Symbol, TokenizedAsset

token = TokenizedAsset(
    instrument_id=InstrumentId.from_str("AAPLx/USD.KRAKEN"), raw_symbol=Symbol("AAPLxUSD"),
    asset_class=AssetClass.EQUITY, base_currency=Currency.from_str("AAPLx"),
    quote_currency=Currency.from_str("USD"), price_precision=2, size_precision=4,
    price_increment=Price.from_str("0.01"), size_increment=Quantity.from_str("0.0001"),
    ts_event=0, ts_init=0,
)
```

## Adapters and evidence

Pinned docs list Kraken for tokenized assets; verify the specific listing in the
adapter guide.

- [Pinned v2 TokenizedAsset definition](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/instruments/tokenized_asset.md)
- [Official website documentation](https://nautilustrader.io/docs/latest/concepts/instruments/tokenized_asset/) (mutable; user-facing reference)
- Source documentation read; example not executed and Python signatures not introspected.
