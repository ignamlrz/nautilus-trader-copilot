# CurrencyPair

`CurrencyPair` models a spot/cash market quoted as base against quote: base is
the exchanged asset, and quote prices one base unit. It covers fiat FX and
crypto spot pairs and uses instrument class `SPOT`.

## Constructor fields

Python uses `instrument_id` (`id` in Rust). Required: `instrument_id: InstrumentId`,
`raw_symbol: Symbol`, `base_currency/quote_currency: Currency`,
`price_precision/size_precision: int`, `price_increment: Price`,
`size_increment: Quantity`, `ts_event/ts_init: int`.
Defaults: `multiplier: Quantity = 1`, `lot_size: Quantity | None = None`,
`max_quantity/min_quantity: Quantity | None = None`,
`max_notional/min_notional: Money | None = None`,
`max_price/min_price: Price | None = None`,
`margin_init/margin_maint: Decimal | None = 0`, `tick_scheme: str | None = None`,
`info: dict | None = None`.

## Trading and implementation notes

- Asset class is `CRYPTOCURRENCY` if either currency is crypto; otherwise `FX`.
- Quote currency is cost and settlement currency; the pair is not inverse.
- There is no expiry, strike, option kind, or derivative-underlying field.
- Match identity, currencies, precision, increments, and limits to venue data;
  they affect prices, order validation, fills, positions, and accounting.
- Do not infer spot from a pair-like symbol: use [`CryptoFuture`](crypto_future.md),
  [`CryptoPerpetual`](crypto_perpetual.md), or an option type for derivatives.

## Python example

Shortened from the documented v2 constructor shape; not executed.

```python
from nautilus_trader.model import Currency, CurrencyPair, InstrumentId, Price, Quantity, Symbol

pair = CurrencyPair(
    instrument_id=InstrumentId.from_str("BTCUSDT.BINANCE"), raw_symbol=Symbol("BTCUSDT"),
    base_currency=Currency.from_str("BTC"), quote_currency=Currency.from_str("USDT"),
    price_precision=2, size_precision=6, price_increment=Price.from_str("0.01"),
    size_increment=Quantity.from_str("0.000001"), ts_event=0, ts_init=0,
)
```

## Adapters and evidence

Pinned docs name Binance, Kraken, OKX, Tardis, Interactive Brokers, and
Hyperliquid as adapter examples; consult the selected integration for coverage.

- [Pinned v2 CurrencyPair definition](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/instruments/currency_pair.md)
- [Official website documentation](https://nautilustrader.io/docs/latest/concepts/instruments/currency_pair/) (mutable; user-facing reference)
- Source documentation read; example not executed and Python signatures not introspected.
