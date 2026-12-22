# Python testing: choose evidence that proves the requirement

Based on the [testing guide](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/developer_guide/testing.md#L1-L441)
and [Python guide](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/developer_guide/python.md).
Consult [provenance](provenance.md) before interpreting the examples.

## Test level

| Requirement | Useful test | What is not enough |
| --- | --- | --- |
| Pure calculation | Small inputs, independent expected value, boundaries, and reset | Importing the class |
| Callback and objects | Signature and direct call with runtime types | Claiming that a subscription occurred |
| Event delivery | Register component, feed runtime, and observe result | Calling `on_bar` manually |
| Orchestration | Real controller and component states/sequence | Mocking create/start |
| Orders and execution | Configured simulated venue, observed commands and events | Merely constructing the order |
| Persistence | Write/read and verify content and types | File existence |

Test at the highest practical level for the approved criterion, but use unit
tests for local logic and invariants. Parameterize repeated cases. Do not add
property testing, fuzzing, or distributed infrastructure without a concrete need.

## Research pattern

1. Agree on the result with the navigator. Record the expected value before
   writing the implementation.
2. Select an equivalent official test and read its fixture, setup, and assertions.
3. Identify which parts use distributed APIs and which depend on the checkout.
4. Prepare controlled data and time, register components, and release resources.
5. Run the test red because the behavior is missing, not because of the environment.
6. Implement the minimum, check for green and affected regressions, then stop.

When using `BacktestEngine`, `add_actor`, `add_strategy`, `run`, `reset`, and
`dispose` are methods introspected on the `2.0.0rc11` wheel. Do not invent
that `BacktestEngine()` without configuration is supported: the constructor in
this revision receives `BacktestEngineConfig`.
Bindings: [engine.rs](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/crates/backtest/src/python/engine.rs#L109-L127).

Use `try/finally` to clean up created resources; do not silence errors. The
decision to reset, cancel, or continue after failure belongs to the contract
and the navigator, not a universal template.

## Fixtures that actually exist

The [internal fixtures](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/tests/conftest.py)
maintain a logging guard during the session, provide IDs, and clean up where
appropriate. Do not copy the entire conftest into the consumer project.

`tests.providers` and `tests.stubs` are checkout imports, not consumer
dependencies. Some providers come from
[nautilus_trader.testkit.providers](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/tests/providers.py#L15-L37).
If using the distributed testkit, verify the specific symbol and whether it
requires external datasets. Do not assume it includes all upstream fixtures.

Some tests read Rust files through checkout paths:
[test_python_handlers.py](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/tests/unit/indicators/test_python_handlers.py).
These are research checks, not portable consumer examples.

## Global state and errors

- Keep business state per instance. If a fixture uses class-level counters,
  reset them between cases; do not carry them into the production design.
- Logging and some Rust components have global state. Isolate processes when
  required by the surface; a successful isolated run does not prove it is safe
  to mix the entire suite in one process.
- Panics may abort the interpreter depending on the debug/release build. Do not
  use `pytest.raises(BaseException)` as a recipe to catch them.
- For potentially aborting paths, follow the official test: signature
  inspection or a subprocess. Do not test dangerous invariants in-process.
- Avoid sleeps, real clocks, unseeded randomness, and external connections in
  deterministic tests.
- Distinguish float tolerances for indicators from exact precision for prices,
  quantities, and money.
- Inside `engine.run()`, callbacks are queued: assert on the event payload and
  observed sequence, not on intermediate cache states that a backtest may skip.
  Components with equal subscription priority have no guaranteed relative
  order between runs. See
  [callback delivery](concepts/actors.md#callback-delivery-during-a-run).

## Tooling: upstream is not the consumer

In a Nautilus checkout, `make pytest` handles the build and isolation. Do not
run it in a consumer project without its Makefile. Use that project's runner
and dependencies there. Do not propose `cargo test --workspace` as the full
gate: upstream uses nextest for isolation; this is Rust context, not a
requirement for the Python user.

Prefer annotated pytest functions, parameterized cases, and scenario names
when the project uses pytest. Do not replace its established runner on your
own initiative. Ruff and typing follow the consumer's configuration, not a
bulk copy of Nautilus's.

## Checklist

- Version and provenance are known; signatures verified in Python.
- The test list was approved before tests were written.
- Expected values derive from the criterion, not the implemented algorithm.
- The test exercises the promised behavior level.
- Data, timestamps, precision, IDs, and cleanup are controlled.
- Exact command and result recorded; tests not run are labeled as such.
- After a change, rerun affected coverage; do not reuse a previous green result.

[Results and reproduction](validation.md).
