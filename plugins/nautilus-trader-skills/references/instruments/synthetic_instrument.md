# SyntheticInstrument

`SyntheticInstrument` represents a local, formula-derived price over component
instruments, such as a spread, basket, or ratio. It is not a venue market and
has no `InstrumentClass` trading category.

## Constructor fields

Python fields: `symbol: Symbol`, `price_precision: int`,
`components: list[InstrumentId]`, `formula: str`, `ts_event/ts_init: int`.
The ID is derived as `symbol.SYNTH`; `price_increment: Price` is derived from
precision. Rust uses a `Vec<InstrumentId>` for components and stores the derived
ID as `id`.

## Data and execution implications

- Formula identifiers must compile against the supplied component IDs. Those
  components must exist and receive the data needed to calculate the expression.
- The synthetic venue is always `SYNTH`. The type has no venue order book,
  orderable market, venue limits, margins, fees, or adapter metadata.
- Use it to represent derived data in the system, not as proof that a broker or
  exchange can execute the formula. Orders require a supported executable market.
- See the pinned [synthetics guide](https://github.com/nautechsystems/nautilus_trader/blob/224ed24dbc1e98f4779a93592a7c7c8e49fafd85/docs/concepts/synthetics.md)
  for formula and synthetic-bar behavior.

## Python example

Shortened from the pinned v2 example; not executed.

```python
from nautilus_trader.model import InstrumentId, Symbol, SyntheticInstrument

synthetic = SyntheticInstrument(
    symbol=Symbol("BTC-LTC"), price_precision=2,
    components=[InstrumentId.from_str("BTC.BINANCE"), InstrumentId.from_str("LTC.BINANCE")],
    formula="(BTC.BINANCE + LTC.BINANCE) / 2.0", ts_event=0, ts_init=0,
)
```

## Adapter and evidence

Local only; component data may originate from any loaded adapter.

- [Pinned v2 SyntheticInstrument definition](https://github.com/nautechsystems/nautilus_trader/blob/224ed24dbc1e98f4779a93592a7c7c8e49fafd85/docs/concepts/instruments/synthetic_instrument.md)
- [Official website documentation](https://nautilustrader.io/docs/latest/concepts/instruments/synthetic_instrument/) (mutable; user-facing reference)
- Source documentation read; example not executed and Python signatures not introspected.
