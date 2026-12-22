# Synthetics: formula-derived instruments

Source:
[synthetics.md](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/synthetics.md),
the [`SyntheticInstrument` stub](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/model/__init__.pyi#L7241-L7274)
and the [DataActor synthetic methods](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/common/__init__.pyi#L598-L599).
For a mutable overview, see the current
[Synthetics documentation](https://nautilustrader.io/docs/latest/concepts/synthetics/);
the pinned revision above remains authoritative for this reference.
Evidence level: **source read**, with the signatures below **introspected on
the `2.0.0rc11` wheel** and the formula example executed on that wheel; no
engine run (registration, quote derivation, emulation triggers) and no upstream
test was run ([provenance](../provenance.md), [validation](../validation.md)).
Constructor fields: see the [SyntheticInstrument sheet](instruments/synthetic_instrument.md).

## What it is / when it matters

A local instrument (venue `SYNTH`, ID `{symbol}.SYNTH`) whose price is a formula
over component instruments, possibly across venues. Uses: subscribe to derived
quotes/trades, build bars from them, and trigger
[emulated orders](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/orders/emulated.md)
via `trigger_instrument_id`. **It cannot be traded directly.**

## Derivation semantics

From [Creating a synthetic instrument](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/synthetics.md#L124-L164):

- Component instruments must already be in the cache; subscribe to each
  component **and** to the synthetic.
- Synthetic quotes derive only from component quotes; synthetic trades only
  from component trades.
- On each component tick the engine combines it with the latest cached prices
  of the others. Nothing is published until **every component has ticked once**.

## Formula language (summary)

Full grammar in
[Formula language](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/synthetics.md#L19-L122).

- Reference components by raw `InstrumentId` text (`/` and `-` allowed; legacy
  `_` for `-` still accepted). Literals are `f64`.
- Operators `+ - * / % ^` (right-assoc `^`; `-2 ^ 2` is `-(2 ^ 2)`), comparisons,
  `== !=`, short-circuit `&& ||`, unary `-`/`!`.
- Locals: `name = expr; …; final_expr` (≤16 names, assigned before use).
- Functions: `abs ceil floor round min max if(cond, a, b)` (only the chosen
  branch evaluates).
- The final result must be **numeric**; ending in an assignment or a boolean is
  invalid. Limits: stack depth 32, nesting depth 128 (weighted sum ≤127 terms).
- Errors: compile rejects unknown symbols, type errors, capacity overflows;
  evaluation rejects wrong input counts and non-finite inputs.

## Python API surface (introspected on the wheel)

| Member | Signature / notes |
| --- | --- |
| `SyntheticInstrument` | `(symbol, price_precision, components, formula, ts_event, ts_init)` |
| `calculate` | `(inputs)`: list of floats in `components` order -> `Price` |
| `calculate_from_map` | `(inputs)`: dict `str(InstrumentId)` -> float -> `Price` |
| `change_formula` | `(formula)`; raises `ValueError` if invalid |
| `is_valid_formula` | `(formula)` -> `bool` |
| `id`, `symbol`, `venue`, `components`, `formula`, `price_precision`, `price_increment`, `ts_event`, `ts_init` | properties |
| `DataActor.add_synthetic` / `update_synthetic` | `(synthetic)` |
| `Cache.synthetic` / `synthetic_ids` / `load_synthetic` | `(instrument_id)` / `()` / `(instrument_id)` |

## Example: formula evaluation offline

Executed on the 2.0.0rc11 wheel.

```python
from nautilus_trader.model import InstrumentId, SyntheticInstrument, Symbol

btc = InstrumentId.from_str("BTCUSDT.BINANCE")
eth = InstrumentId.from_str("ETH-USDT-SWAP.OKX")
synth = SyntheticInstrument(
    symbol=Symbol("BTC-ETH:MIX"),
    price_precision=2,
    components=[btc, eth],
    formula=f"spread = {btc} - {eth}; if(spread > 0, spread, -spread)",
    ts_event=0,
    ts_init=0,
)
print(synth.id, synth.price_increment)                    # BTC-ETH:MIX.SYNTH 0.01
print(synth.calculate([50000.0, 3000.0]))                 # 47000.00 (components order)
print(synth.calculate_from_map({str(btc): 3000.0, str(eth): 50000.0}))  # 47000.00
print(synth.is_valid_formula(f"{btc} * 2"), synth.is_valid_formula(f"{btc} > 1"))  # True False
synth.change_formula(f"({btc} + {eth}) / 2")
print(synth.calculate([50000.0, 3000.0]))                 # 26500.00
for bad in ([1.0], [float("nan"), 1.0]):
    try:
        synth.calculate(bad)
    except ValueError as e:
        print(e)  # Expected 2 input values, received 1 / Non-finite input price for component ...
```

`change_formula(f"{btc} > 1")` raised `ValueError: Expression result must be
numeric, found bool`.

## Example: registration in a component

Not executed: requires a registered actor/strategy with component instruments in
the cache. Pattern from the pinned guide:

```python
synthetic = SyntheticInstrument(...)          # as above, ts from self.clock.timestamp_ns()
self.add_synthetic(synthetic)
self.subscribe_quotes(synthetic.id)           # plus each component's quotes
# later
synthetic = self.cache.synthetic(synthetic.id)
synthetic.change_formula(new_formula)
self.update_synthetic(synthetic)
```

## Doc-vs-wheel notes

- The guide's performance tables (ns timings on Apple M4 Pro) were not
  reproduced; do not cite them as properties of the consumer's platform.
- `calculate`/`calculate_from_map` are not described in the guide; they are
  present on the wheel and return a `Price` rounded to `price_precision`.

## Questions for the navigator

- Which components, which venues, and quote- or trade-derived output?
- What price precision should the synthetic carry?
- What should happen until every component has ticked, or when one goes stale
  (the synthetic keeps using the last cached component price)?
- Will it trigger emulated orders? On which executable instrument?
- Who is allowed to change the formula at runtime, and how is that audited?

## Pitfalls

- Expecting to submit orders on a `.SYNTH` instrument.
- Subscribing only to the synthetic, not to its components.
- Mixing quote components with trade subscriptions (no cross-derivation).
- Formulas ending in an assignment or boolean; `calculate` inputs out of order.
- Treating a cross-venue synthetic as time-synchronized: it combines latest
  cached prices, not aligned snapshots.

## Checklist

- [ ] Components cached and subscribed before the synthetic is added.
- [ ] Formula validated with `is_valid_formula` and offline `calculate` cases.
- [ ] Precision and stale-component behavior decided by the navigator.
- [ ] Emulation-trigger usage reviewed against the executable instrument.
