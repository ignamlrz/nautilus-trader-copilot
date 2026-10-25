# PerpetualContract

`PerpetualContract` models a generic perpetual swap across asset classes. Use it
when the venue's product is not represented by the crypto-specific
[`CryptoPerpetual`](crypto_perpetual.md). Instrument class: `SWAP`.

## Constructor fields

Python uses `instrument_id` (`id` in Rust). Required: `instrument_id: InstrumentId`,
`raw_symbol: Symbol`, `underlying: str`, `asset_class: AssetClass`,
`quote_currency/settlement_currency: Currency`, `is_inverse: bool`,
`price_precision/size_precision: int`, `price_increment: Price`,
`size_increment: Quantity`, `ts_event/ts_init: int`.
`base_currency: Currency | None = None` (required for inverse contracts);
`multiplier/lot_size: Quantity = 1`; quantity/notional/price limits `None`;
margin rates `0`; `tick_scheme=None`, `info=None`. No activation or expiry.

## Settlement and execution notes

- Linear contracts typically settle in quote currency. The base currency is
  required for inverse contracts; verify actual cost/settlement conventions.
- No expiry means it is not a dated [`FuturesContract`](futures_contract.md).
- Underlying, asset class, currencies, inverse flag, precision, increments,
  margins, and limits shape order sizing and accounting.
- Prefer `CryptoPerpetual` when the underlying is a crypto currency and the
  crypto-specific type matches venue semantics.

## Python example

Shortened from the pinned v2 example; not executed.

```python
from nautilus_trader.model import AssetClass, Currency, InstrumentId, PerpetualContract, Price, Quantity, Symbol

swap = PerpetualContract(
    instrument_id=InstrumentId.from_str("EURUSD-PERP.AX"), raw_symbol=Symbol("EURUSD-PERP"),
    underlying="EURUSD", asset_class=AssetClass.FX, base_currency=Currency.from_str("EUR"),
    quote_currency=Currency.from_str("USD"), settlement_currency=Currency.from_str("USD"),
    is_inverse=False, price_precision=5, size_precision=0,
    price_increment=Price.from_str("0.00001"), size_increment=Quantity.from_int(1),
    ts_event=0, ts_init=0,
)
```

## Adapters and evidence

Pinned docs list Architect AX and Binance for the documented perpetual use cases.

- [Pinned v2 PerpetualContract definition](https://github.com/nautechsystems/nautilus_trader/blob/224ed24dbc1e98f4779a93592a7c7c8e49fafd85/docs/concepts/instruments/perpetual_contract.md)
- [Official website documentation](https://nautilustrader.io/docs/latest/concepts/instruments/perpetual_contract/) (mutable; user-facing reference)
- Source documentation read; example not executed and Python signatures not introspected.
