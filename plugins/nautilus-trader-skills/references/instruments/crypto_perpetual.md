# CryptoPerpetual

`CryptoPerpetual` models a crypto perpetual future/swap with no expiry.
Instrument class: `SWAP`; asset class: `CRYPTOCURRENCY`.

## Constructor fields

Python uses `instrument_id` (`id` in Rust). Required: `instrument_id: InstrumentId`,
`raw_symbol: Symbol`, `base_currency/quote_currency/settlement_currency: Currency`,
`is_inverse: bool`, `price_precision/size_precision: int`,
`price_increment: Price`, `size_increment: Quantity`, `ts_event/ts_init: int`.
Defaults: `multiplier/lot_size: Quantity = 1`; quantity/notional/price limits
`None`; margin rates `0`; `tick_scheme=None`, `info=None`. No activation or expiry.

## Settlement and execution notes

- Linear contracts typically settle in quote currency; inverse contracts in base;
  quanto contracts in a third currency. Cost currency is base for inverse,
  settlement for quanto, and quote otherwise.
- Funding is separate data (for example, `FundingRateUpdate`), not an instrument
  field. Subscriptions/processing for funding require the relevant data support.
- The currency mapping, inverse flag, multiplier, precision, increments, and
  limits affect sizing, notional, fills, positions, and PnL.
- Compare [`CryptoFuture`](crypto_future.md) for an expiring contract and
  [`PerpetualContract`](perpetual_contract.md) for a generic non-crypto swap.

## Python example

Shortened from the pinned v2 example; not executed.

```python
from nautilus_trader.model import CryptoPerpetual, Currency, InstrumentId, Price, Quantity, Symbol

swap = CryptoPerpetual(
    instrument_id=InstrumentId.from_str("ETHUSDT-PERP.BINANCE"),
    raw_symbol=Symbol("ETHUSDT"), base_currency=Currency.from_str("ETH"),
    quote_currency=Currency.from_str("USDT"), settlement_currency=Currency.from_str("USDT"),
    is_inverse=False, price_precision=2, size_precision=3,
    price_increment=Price.from_str("0.01"), size_increment=Quantity.from_str("0.001"),
    ts_event=0, ts_init=0,
)
```

## Adapters and evidence

Pinned docs name Binance, Bybit, dYdX, Hyperliquid, Kraken, OKX, and Tardis.

- [Pinned v2 CryptoPerpetual definition](https://github.com/nautechsystems/nautilus_trader/blob/224ed24dbc1e98f4779a93592a7c7c8e49fafd85/docs/concepts/instruments/crypto_perpetual.md)
- [Official website documentation](https://nautilustrader.io/docs/latest/concepts/instruments/crypto_perpetual/) (mutable; user-facing reference)
- Source documentation read; example not executed and Python signatures not introspected.
