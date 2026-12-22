# Indicators

An indicator has incremental state, inputs, warm-up, and reset behavior. It
does not by itself define a strategy, actionable signal, or risk policy.
This reference examines EMA as bounded evidence, not all indicators.

## Verified API and semantics

Import: `from nautilus_trader.indicators import ExponentialMovingAverage`.

[Binding Python](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/crates/indicators/src/python/average/ema.rs#L28-L120):

| Superficie | Forma |
| --- | --- |
| Constructor | `ExponentialMovingAverage(period, price_type=None)` |
| Entradas numericas | `update_raw(value)` |
| Typed data | `handle_quote_tick(quote)`, `handle_trade_tick(trade)`, `handle_bar(bar)` |
| Reset | `reset()` |
| Propiedades | `value`, `count`, `initialized`, `has_inputs`, `period`, `alpha`, `price_type` |

These are properties, not methods to call as `initialized()`. Do not rename
handlers by analogy with `Strategy.on_quote`: Python indicators retain the
names in the table in this revision. The binding validates the precision of
typed inputs.

[EMA core](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/crates/indicators/src/average/ema.rs)
and [Python tests](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/tests/unit/indicators/test_ema.py):
one input for period 10 does not imply initialization; the test expects a value
of 0.0 before warm-up. For period 3 and inputs 1, 2, 3, the test expects 2.0.
Reset returns a value of 0.0 and `initialized=False`. Do not replace this with
a formula remembered from another library.

These are official test results, not parameters to choose for the user's
strategy. See [executed results](validation.md).

## Strategy integration

`Strategy.register_indicator_for_bars(bar_type, indicator)` was verified by
introspection. For quotes, rc11 renamed the registration method to
`register_indicator_for_quotes` (the wheel exposes `register_indicator_for_bars`,
`register_indicator_for_quotes`, and `register_indicator_for_trades`; the rc8
name `register_indicator_for_quote_ticks` is absent). The official test uses it
with `subscribe_quotes`:
[test_bar_aggregation.py:179-216](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/tests/unit/backtest/test_bar_aggregation.py#L179-L216).
The indicator handlers themselves keep their names (`handle_quote_tick`, etc.).

That test verifies that an EMA configured for LAST and fed with quotes does
not abort and remains uninitialized. A completed backtest does not prove that
the indicator received the expected price type.

The delegation test for
[Python-to-Rust handlers](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/tests/unit/indicators/test_python_handlers.py)
inspects source files: it is not a portable test when only the wheel is available.

## Questions and procedure

The navigator decides the indicator, period, input/price type, behavior during
warm-up, and what happens on reset. Do not choose trading defaults.

1. Verify the specific indicator; do not extrapolate all EMA signatures.
2. Approve a small numeric test with an independent expected value.
3. Check the relevant initial state, warm-up transition, and reset.
4. If the story requires engine data, add an approved integration test. An
   isolated `update_raw` does not test subscription.
5. Define tolerances only when justified by the float contract.

Do not add custom indicators, alternative libraries, or optimizations without
an approved need. This reference does not certify their interoperability.

## Checklist

- Inputs, period, and price decided by the user.
- Python API properties and handlers verified.
- Warm-up and reset tested with states and values, not just absence of errors.
- Subscription/integration verified if required by the criterion.
- Expected values are not recalculated with the implementation under test.
