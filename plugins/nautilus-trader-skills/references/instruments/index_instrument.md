# IndexInstrument

`IndexInstrument` represents a reference index or benchmark series. It has asset
class `INDEX` and instrument class `SPOT`, but it is not an orderable market.

## Constructor fields

Python uses `instrument_id` (`id` in Rust). Required: `instrument_id: InstrumentId`,
`raw_symbol: Symbol`, `currency: Currency`, `price_precision/size_precision: int`,
`price_increment: Price`, `size_increment: Quantity`, `ts_event/ts_init: int`.
Optional/default: `tick_scheme: str | None = None`, `info: dict | None = None`.
The model does not provide limits, margins, fees, multiplier, expiry, or settlement
currency fields.

## Data and trading implications

- Use it to identify and normalize reference prices; do **not** submit orders
  against the index instrument.
- If the use case needs an executable market, select the actual index future or
  option and its venue definition: see [`FuturesContract`](futures_contract.md)
  and [`OptionContract`](option_contract.md).
- Data and derived portfolio calculations can reference the index ID, but its
  presence does not imply venue tradability or order support.

## Python example

Shortened from the pinned v2 example; not executed.

```python
from nautilus_trader.model import Currency, IndexInstrument, InstrumentId, Price, Quantity, Symbol

index = IndexInstrument(
    instrument_id=InstrumentId.from_str("SPX.XCBO"), raw_symbol=Symbol("SPX"),
    currency=Currency.from_str("USD"), price_precision=2, size_precision=0,
    price_increment=Price.from_str("0.01"), size_increment=Quantity.from_int(1),
    ts_event=0, ts_init=0,
)
```

## Adapters and evidence

Pinned docs list Interactive Brokers for index definitions. This is not a
tradability claim; compare [`Equity`](equity.md) for a listed cash security.

- [Pinned v2 IndexInstrument definition](https://github.com/nautechsystems/nautilus_trader/blob/224ed24dbc1e98f4779a93592a7c7c8e49fafd85/docs/concepts/instruments/index_instrument.md)
- [Official website documentation](https://nautilustrader.io/docs/latest/concepts/instruments/index_instrument/) (mutable; user-facing reference)
- Source documentation read; example not executed and Python signatures not introspected.
