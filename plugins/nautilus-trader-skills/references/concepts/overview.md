# Overview: domain model and value types

Source:
[overview.md](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/overview.md),
with the value-type behavior also checked against the
[installation precision-mode section](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/getting_started/installation.md#precision-mode)
and the [`Price`/`Quantity`/`Money` stubs](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/model/__init__.pyi).
For a mutable overview, see the current
[Overview documentation](https://nautilustrader.io/docs/latest/concepts/overview/);
the pinned revision above remains authoritative for this reference.
Evidence level: **source read**, with value bounds, UUID and bar validation, and
timestamp formatting **executed on the `2.0.0rc11` wheel**; no upstream test was run
([provenance](../provenance.md), [validation](../validation.md)).
Runtime-specific behavior is in [Python](python.md) and [Rust](rust.md).

## What it is / when it matters

NautilusTrader uses one domain model for backtest, sandbox, and live runs: the
same instrument, order, position, and value types appear in every mode. Read
this page before writing any code that builds prices, sizes, money amounts,
bar types, identifiers, or timestamps, because those values are validated at
construction and a wrong precision or step fails early.

## Timestamps

- Timestamps are integer **UnixNanos** (nanoseconds since the Unix epoch).
- `unix_nanos_to_iso8601` renders them as ISO 8601 UTC with nanosecond precision by default.
  The `nanos_precision=False` option renders millisecond precision.

## UUIDs

- `UUID4` is the UUID type in `nautilus_trader.core`. `UUID4.from_str` rejects other versions.
- The wheel also accepts the non-hyphenated and uppercase forms; the source page does not mention this.

## Data types and bar aggregations

- Market data types (quotes, trades, bars, order book) are described in the
  [pinned data index](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/data/index.md);
  book behavior is in [order book](order_book.md). Custom payloads are in
  [custom data](custom_data.md).
- `BarAggregation` has 18 members on the wheel, matching the source list.
- `BarSpecification(step, aggregation, price_type)` validates `step` against the
  aggregation's period. Divisibility rules verified on the wheel:

| Aggregation | `step` must | Verified on the wheel |
| --- | --- | --- |
| `MILLISECOND` | divide 1000, and not equal 1000 | `1000` rejected (wheel) |
| `SECOND`, `MINUTE` | divide 60 | `7` for `SECOND` rejected |
| `HOUR` | divide 24 | source rule |
| `MONTH` | divide 12 | source rule |

A bar type that fails this check reports the message through `BarType.from_str` with an
"invalid token" wording, which hides the real cause. Build `BarSpecification` first when debugging.

## Account, order, and enum types

- `AccountType` on the wheel: `BETTING`, `CASH`, `MARGIN`, `WALLET`.
- `OrderType` has 9 members and `TimeInForce` has 7, matching the source list.
- `ContingencyType`: `NO_CONTINGENCY`, `OCO`, `OTO`, `OUO`.
- `PriceType` has **5** members on the wheel: `ASK`, `BID`, `LAST`, `MARK`, `MID`.
  The source list omits `MARK`; treat the wheel as authoritative and check your build.

## Value types and precision mode

`Price`, `Quantity`, and `Money` are fixed-point values backed by a raw integer whose width
depends on the precision mode chosen at compile time. Official Python wheels use
**high-precision** (128-bit, 16 decimals). Pure Rust builds default to standard precision unless
the `high-precision` feature is enabled.

High-precision bounds (source table, verified on the wheel):

| Type | Raw backing | Max precision | Min value | Max value |
| --- | --- | --- | --- | --- |
| `Price` | `i128` | 16 | -17,014,118,346,046 | 17,014,118,346,046 |
| `Money` | `i128` | 16 | -17,014,118,346,046 | 17,014,118,346,046 |
| `Quantity` | `u128` | 16 | 0 | 34,028,236,692,093 |

Standard-precision (64-bit, 9 decimals) bounds from the source table are **not verified**
on this wheel; a standard build is required to check them.

Rules that matter in practice:

- `Price(1, 17)` raises `ValueError` (precision above 16 in the float path).
- `Price.from_str` with 17 decimals is accepted on the wheel, so do not rely on the float
  path's cap to validate string input. Check precision explicitly.
- Overflow raises `ValueError`, not `OverflowError`, with a "raw value outside valid range" message.
- `Quantity` has a minimum of 0 in the source table; the wheel's bounds match it.

## Capability matrix pointer

The Rust-vs-Python capability matrix is in [Rust](rust.md#capability-matrix). The matrix
lists components such as DataEngine, RiskEngine, and TWAP that are not all exposed as
Python runtime classes; read the Python page before assuming a name is importable.

## Examples

Executed on the 2.0.0rc11 wheel (value bounds, UUID4, bar validation, timestamp formatting):

```python
from nautilus_trader.core import UUID4
from nautilus_trader.core.datetime import unix_nanos_to_iso8601
from nautilus_trader.model import BarAggregation, BarSpecification, Currency, Money, Price, PriceType, Quantity

# Bounds (high-precision wheel)
print(Price.from_str("17014118346046"), Quantity.from_str("34028236692093"), Money(17014118346046, Currency.from_str("USD")))
for label, fn in [
    ("Price 17 decimals", lambda: Price(1, 17)),
    ("Price overflow", lambda: Price.from_str("17014118346047")),
    ("UUID v1", lambda: UUID4.from_str("00000000-0000-1000-8000-000000000000")),
    ("Bar 7 SECOND", lambda: BarSpecification(7, BarAggregation.SECOND, PriceType.LAST)),
    ("Bar 1000 MILLISECOND", lambda: BarSpecification(1000, BarAggregation.MILLISECOND, PriceType.LAST)),
]:
    try:
        fn()
        print(label, "accepted")
    except ValueError as e:
        print(label, "->", e)
print(unix_nanos_to_iso8601(1704468645123456789))
print(unix_nanos_to_iso8601(1704468645123456789, nanos_precision=False))
```

Observed output (abbreviated):

```text
17014118346046 34028236692093 17014118346046.00 USD
Price 17 decimals -> `precision` exceeded maximum float precision (16), use `Price::from_wei()` for wei values instead
Price overflow -> raw value 170141183460470000000000000000 outside valid range [...]
UUID v1 -> UUID is not version 4
Bar 7 SECOND -> Invalid step in bar_type.spec.step: 7 for aggregation=SECOND. step must evenly divide 60 (so it is periodic).
Bar 1000 MILLISECOND -> Invalid step in bar_type.spec.step: 1000 for aggregation=MILLISECOND. step must not be 1000. ...
2024-01-05T15:30:45.123456789Z
2024-01-05T15:30:45.123Z
```

Not executed: the standard-precision build (no 64-bit wheel is available here).

## Pitfalls

- Do not compare raw integers across precision modes; values from a standard build and a high-precision
  build are not interchangeable.
- Matching on `ValueError` message text; match on the exception type and treat wording as version-specific.
- Using `BarType.from_str` to debug a bar step: build `BarSpecification` directly to see the real rule.
- Assuming the source's `PriceType` list is complete: the wheel includes `MARK`.

## Questions for the navigator before choosing

- Which precision mode does the target build use? Confirm before persisting raw values.
- Which bar aggregation and step does the strategy need? That choice is the navigator's, not a default here.
- Which timestamp format will downstream systems expect (nanosecond or millisecond)?

## Checklist

- [ ] Precision mode of the build confirmed (high-precision wheel for Python).
- [ ] Values constructed through `from_str` with explicit precision.
- [ ] Bar step validated with `BarSpecification` before use.
- [ ] Timestamps kept as UnixNanos; rendered only at the edge.
- [ ] Identifiers use UUID4 where the source requires it.
