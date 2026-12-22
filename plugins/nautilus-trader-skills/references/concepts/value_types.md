# Value types: Price, Quantity, Money

Source:
[value_types.md](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/value_types.md)
and the model stubs for
[`Money`](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/model/__init__.pyi#L3748-L3792),
[`Price`](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/model/__init__.pyi#L6618-L6666), and
[`Quantity`](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/model/__init__.pyi#L6667-L6714).
For a mutable overview, see the current
[Value Types documentation](https://nautilustrader.io/docs/latest/concepts/value_types/);
the pinned revision above remains authoritative for this reference.
Evidence level: **source read**, with the signatures below **introspected on
the `2.0.0rc11` wheel** and both examples **executed**; no upstream test was
run ([provenance](../provenance.md), [validation](../validation.md)).
Raw-width tables (64/128-bit) are summarized in [overview](overview.md#value-types-and-precision-mode).

## What it is / when it matters

Immutable fixed-point types used everywhere money, prices, and sizes appear:
orders, fills, positions, accounts, market data. They matter whenever a story
computes, compares, formats, or persists amounts.

| Type | Purpose | Signed | Currency |
| --- | --- | --- | --- |
| `Quantity` | Sizes, order amounts, positions | No | - |
| `Price` | Prices, quotes, levels | Yes | - |
| `Money` | Amounts, PnL, balances | Yes | Yes |

## Semantics (summarized from the pinned page)

- **Immutability**: operations return new objects; accumulate by reassignment
  ([Immutability](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/value_types.md#L16-L39)).
- **Same-type `+`/`-`** return the same type; same-type `*`, `/`, `//`, `%`
  return `Decimal` (unit change made explicit). Mixed with `int`/`Decimal` →
  `Decimal`; with `float` → `float`, both directions
  ([Arithmetic](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/value_types.md#L41-L162)).
- **Unary**: `-Quantity` returns `Decimal` (unsigned type); `round(x)` returns
  `Decimal` for all three types.
- **Precision is display, not identity**: `Price("1.23") == Price("1.230")`;
  arithmetic takes the max precision of the operands
  ([Precision handling](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/value_types.md#L164-L218)).
- **Persistence**: Parquet/Arrow market-data files store one precision per
  file; do not consolidate files written before and after a tick-size change.
- **Money**: `+`/`-` require matching currencies. `Money(...)`, `from_str`,
  `from_decimal` round to currency precision; `from_decimal_exact`/`from_str_exact`
  keep finer digits or reject loss
  ([Money](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/value_types.md#L239-L279)).
- **Float limit**: `float()`, `as_double()`, and float-operand arithmetic raise
  `ValueError` above 16 decimals. The page's table lists Python APIs that raise
  for such values (`Portfolio.statistics()`, `PortfolioAnalyzer.add_positions()`,
  `GreeksCalculator`, `BacktestEngine.get_result()`/`run()`/`end()`), and
  components that log and skip
  ([Converting](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/value_types.md#L301-L348)).
  Those rows were **not executed** here.

Instrument-level constraints (tick size, size increment) are in
[instruments](instruments/index.md); a valid `Price` is not necessarily valid
for an instrument.

## Python API surface (introspected on the wheel)

| Callable | Signature |
| --- | --- |
| `Price` / `Quantity` | `(value, precision)` |
| `Money` | `(amount, currency)` |
| `Price.from_str` / `Quantity.from_str` / `Money.from_str` | `(value)`; `Money` expects `"1000.00 USD"` |
| `Price.from_raw` / `Quantity.from_raw` | `(raw, precision)` |
| `Money.from_raw` | `(raw, currency)` |
| `Price.from_decimal` / `Quantity.from_decimal` | `(decimal)` (precision from the `Decimal` scale) |
| `Price.from_decimal_dp` / `Quantity.from_decimal_dp` | `(decimal, precision)` — docstring: banker's rounding |
| `Money.from_decimal` / `Money.from_decimal_exact` | `(value, currency)` |
| `Money.from_str_exact` | `(value)` |
| `Price.from_int` / `Quantity.from_int` | `(value)` |
| `Price.from_mantissa_exponent` / `Quantity.…` | `(mantissa, exponent, precision)` |
| `Price.zero` / `Quantity.zero` / `Money.zero` | `(precision=0)` / `(precision=0)` / `(currency)` |
| `checked_add`, `checked_sub` (all three) | `($self, other)` → value or `None` |
| `Quantity.saturating_sub` | `($self, other)` → floors at zero |
| `as_decimal`, `as_double`, `to_formatted_str`, `is_zero`, `is_positive` | `($self)` |
| Properties | `raw`, `precision` (`Price`/`Quantity`), `currency` (`Money`) |
| `Currency` | `(code, precision, iso4217, name, currency_type)`; `Currency.from_str(code)` |

`saturating_sub` and the `checked_*` methods are in the stubs but not on the
upstream page.

## Example: arithmetic, precision, rounding

Executed on the 2.0.0rc11 wheel.

```python
from decimal import Decimal

from nautilus_trader.model import Price, Quantity

p = Price.from_str("100.50")
print(repr(p + Price.from_str("0.25")))        # Price(100.75)
print(repr(p * Price.from_str("0.25")))        # Decimal('25.1250')
print(repr(p + 1), repr(p + 1.0), repr(p + Decimal("1")))
print(repr(-Quantity.from_str("10")), repr(abs(Price.from_str("-1.5"))))
print(repr(round(Price.from_str("1.235"), 2)))  # Decimal('1.24')

a, b = Price.from_str("1.23"), Price.from_str("1.230")
print(a == b, str(a), str(b), a.precision, b.precision, a.raw == b.raw)
r = Price.from_str("100.5") + Price.from_str("0.125")
print(r, r.precision)                          # max precision of operands

print(Price(1.005, precision=2), Price.from_str("1.005"))  # float input vs exact string
print(Price.from_decimal_dp(Decimal("1.245"), 2))          # half-even: 1.24
print(Quantity.from_str("100.5").precision, Price.from_raw(a.raw, 2))
```

Observed output: `Price(100.75)`; `Decimal('25.1250')`;
`Decimal('101.50') 101.5 Decimal('101.50')`; `Decimal('-10') Price(1.5)`;
`Decimal('1.24')`; `True 1.23 1.230 2 3 True`; `100.625 3`; `1.00 1.005`;
`1.24`; `1 1.23`. `hash(a) == hash(b)` was also `True`.

Observations: `raw` for `1.23` is `12300000000000000` (scale 10^16 on this
high-precision wheel), so `raw` values are build-dependent; do not persist or
compare them across builds. `Price(1.005, 2)` gives `1.00` because the float
input is binary (`0.125` → `0.13`, `0.135` → `0.14` were also observed); the
string and `Decimal` constructors avoid that.

## Example: constraints and Money

Executed on the 2.0.0rc11 wheel.

```python
from decimal import Decimal

from nautilus_trader.model import Currency, Money, Quantity

USD, EUR = Currency.from_str("USD"), Currency.from_str("EUR")
for bad in (
    lambda: Quantity.from_str("50") - Quantity.from_str("100"),
    lambda: Money(100, USD) + Money(50, EUR),
):
    try:
        bad()
    except ValueError as e:
        print("ValueError:", e)
print(Quantity.from_str("50").checked_sub(Quantity.from_str("100")))     # None
print(Quantity.from_str("50").saturating_sub(Quantity.from_str("100")))  # 0

print(Money(1.0001, USD), Money.from_str("1.0001 USD"))  # rounded to currency precision
exact = Money.from_decimal_exact(Decimal("1.0001"), USD)
print(exact, exact.currency.precision, Money.from_str_exact("1.0001 USD") == exact)
try:
    Money.from_decimal_exact(1.0001, USD)
except TypeError as e:
    print("TypeError:", e)

total = Money.zero(USD)
for amount in ("100.00 USD", "50.00 USD"):
    total = total + Money.from_str(amount)
print(total, type(total).__name__)
```

Observed: `Quantity subtraction would result in negative value: 50 - 100`;
`Currency mismatch: USD vs EUR`; `None`; `0`; `1.00 USD 1.00 USD`;
`1.0001 USD 2 True`; `TypeError: value must be a Decimal`; `150.00 USD Money`.

## Doc vs wheel

- The page says `Quantity(-100, precision=0)` raises "Quantity cannot be
  negative". The wheel raises `ValueError` with
  `invalid f64 for 'value' not in range [0, 34028236692093], was -100`. Match
  on the type, not the message.
- `Price(1, precision=17)` raises `ValueError` (max float precision 16), but
  `Price.from_str("1.12345678901234567")` was accepted with precision 17;
  `float()` on it then raised `ValueError: Fixed-point precision 17 exceeds
  maximum float precision 16`. Consistent with the float-limit section; the
  string path is not capped at 16.

## Questions for the navigator

- Which constructor is the source of truth: string, `Decimal`, or float? Who
  rounds, and with which rule?
- Which precision applies (instrument, currency, or exact)? Must sub-currency
  digits in `Money` be preserved (`*_exact`) or rounded?
- Should a negative `Quantity` result be an error, `None` (`checked_sub`), or
  zero (`saturating_sub`)? This is a behavior decision, not a default.
- Are values exported as floats anywhere (reports, analysis, external APIs)?

## Pitfalls

- Building `Price`/`Quantity` from floats and expecting decimal rounding.
- Treating `Price * Quantity` or `Quantity / Quantity` results as value types
  (they are `Decimal`), or `-qty` as a `Quantity`.
- Mixing `float` operands and silently losing exactness.
- Comparing `str(x)` to test equality; precision changes the string, not the value.
- Adding `Money` in different currencies; conversion is a navigator decision.
- Persisting `raw` values or merging Parquet files with different precisions.

## Checklist

- [ ] Constructor and rounding rule agreed with the navigator.
- [ ] Precision source identified (instrument, currency, exact).
- [ ] Negative/insufficient quantity behavior decided.
- [ ] `Decimal` vs `float` results handled at each boundary.
- [ ] Error types (`ValueError`, `TypeError`) asserted by type, not message.
