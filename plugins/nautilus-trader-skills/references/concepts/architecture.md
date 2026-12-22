# NautilusTrader v2 map

General overview for backlog/story and reference router for pair. Pinned
sources: [architecture](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/architecture.md),
[overview](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/overview.md),
[Python](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/python.md),
and [Rust](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/rust.md).
Supplemental current pages: [Architecture](https://nautilustrader.io/docs/latest/concepts/architecture/),
[Overview](https://nautilustrader.io/docs/latest/concepts/overview/),
[Python](https://nautilustrader.io/docs/latest/concepts/python/), and
[Rust](https://nautilustrader.io/docs/latest/concepts/rust/). These `/latest/`
pages are mutable; the pinned sources remain authoritative for this reference.
Revision, artifact, and limits: [provenance](../provenance.md).

## Modelo mental

Python configures and composes components; the Rust/PyO3 core implements the
runtime. The kernel coordinates engines, cache, portfolio, trader, and
messaging. Data reaches the DataEngine; subscriptions and requests determine
how it reaches components. Strategies issue commands subject to risk and
execution; events update state. A command accepted locally is not equivalent
to an operation confirmed by a venue.

| Component | Responsibility | Reference for pair |
| --- | --- | --- |
| DataActor | Data, events, and lifecycle; no order management | [Actors/strategies](actors.md) |
| Strategy | Trading behavior, commands, and order/position events | [Actors/strategies](actors.md) |
| Controller | Create and control registered actors/strategies | [Controllers](../controllers.md) |
| Indicator | Incremental calculation, inputs, warm-up, and reset | [Indicators](../indicators.md) |
| DataEngine | Requests, subscriptions, and data distribution | Map of sources below |
| MessageBus | Messaging between components; choose a style | [Messaging styles](message_bus.md) |
| Configuration | Typed settings for components, engines, and nodes | [Configuration](configuration.md) |
| Logging | Component output and runtime log settings | [Logging](logging.md) |
| RiskEngine / ExecutionEngine | Validation, commands, state, and execution | Map of sources below |
| Cache | Queryable state and shared bytes | [Cache](cache.md) |
| Portfolio | Derived calculations | Map of sources below |
| BacktestEngine / BacktestNode | Historical replay and simulated execution | [Backtesting](backtesting/index.md) |
| Native plugin | Rust artifact and ABI contract, not a Copilot plugin | [Native limits](../native-plugins.md) |

Backtest uses historical data and simulated execution. Sandbox uses real-time
data and simulated execution. Live connects to venues. Sharing components does
not make failures, timing, and results equivalent across these environments.

## Python structure and the Rust boundary

For this Python-focused library, think of the system in these layers:

| Layer | Role | Planning implication |
| --- | --- | --- |
| Python application | Configures and composes the system; owns user components, analysis, and Python integrations | Backlog and story should begin with the user's behavior and existing Python project |
| PyO3 public surface | Validates and converts calls between Python and Rust-owned state | Use documented Python classes and generated stubs; do not rely on private bindings |
| Rust core | Owns engines, domain state, routing, accounting, and runtime execution | Treat as runtime context, not an automatic request to implement Rust |

Python user components are public subclasses such as `DataActor`, `Strategy`,
`ExecutionAlgorithm`, and `Controller`. They run within the Nautilus runtime;
Python callbacks execute on the event-processing thread and should return
promptly. During a run they are queued and delivered in publication order,
not nested inside the publishing call; see
[callback delivery](actors.md#callback-delivery-during-a-run).
Cache, portfolio, engines, and nodes can be Python wrappers
over Rust-owned state, not independent Python-owned copies.

Rust is relevant when a requirement truly needs native traits, crate-level
control, or a change unavailable through the Python API. Do not translate a
Rust symbol or internal component into a Python API by analogy. If the
requested outcome appears to need Rust-only work, make that boundary visible
and ask the navigator rather than selecting a different approach.

## Using architecture in backlog and story

- **Backlog:** use this map to understand the Python composition and runtime
  boundaries, then ask about the user's outcome, environment, data, and
  constraints. Do not create stories just to mirror components or layers.
- **Story:** check which existing Python-facing component or system boundary
  matters to the approved behavior. Keep acceptance criteria observable to
  the user; do not prescribe an internal engine, actor, or Rust layer unless
  the navigator chose that approach.
- If a story depends on a specific instrument type, use the
  [instrument reference](instruments/index.md) to ask about the asset,
  contract, venue, and relevant precision/limits. Do not guess or substitute
  an instrument from its symbol alone.

## Using it for vertical stories

A story should produce a useful result for the user, spanning only the
components needed. Do not automatically turn the table into tasks. Do not
require every project to have controllers, separate actors, or persistence.

Backlog asks about the objective, data, environment, and constraints. Story
checks that the requested behavior is verifiable and feasible. Pair chooses
APIs only within the approved approach and raises any new decisions.

## Further research map

These paths have been identified, but **are not complete, verified recipes**
in this deliverable. Open the specific sources and tests before implementing.
Do not assume signatures or behavior from this table.

| Topic | Documentation in the reference commit | Where to find evidence |
| --- | --- | --- |
| Data and requests | [data](https://github.com/nautechsystems/nautilus_trader/tree/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/data) | `crates/data/`, `python/tests/unit/data/` |
| Messages and signals | See [messaging](message_bus.md); [message_bus.md](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/message_bus.md) | `crates/common/src/python/actor.rs`, `python/tests/unit/test_direct_messaging.py` |
| Backtests and data | See [backtesting](backtesting/index.md); [pinned source guide](https://github.com/nautechsystems/nautilus_trader/tree/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/backtesting) | `crates/backtest/src/python/`, `python/tests/unit/backtest/` |
| Execution | [execution](https://github.com/nautechsystems/nautilus_trader/tree/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/execution) | `crates/execution/`, `python/tests/unit/execution/` |
| Execution algorithms | [Python tests](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/tests/unit/backtest/test_backtest_engine_exec_algorithms.py) | `crates/trading/src/python/algorithm.rs` |
| Cache and portfolio | See [cache](cache.md); [cache.md](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/cache.md) | `python/tests/unit/common/`, `python/tests/unit/portfolio/` |
| Instrument types and symbology | See [instrument reference](instruments/index.md); [pinned instrument docs](https://github.com/nautechsystems/nautilus_trader/tree/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/instruments) | `docs/concepts/instruments/` |
| Persistence | [persistence tests](https://github.com/nautechsystems/nautilus_trader/tree/94490f6e9c61db83253c19a082f45c4ab1079772/python/tests/persistence) | `crates/persistence/`, `python/tests/unit/persistence/` |

Adapters and venue-specific contracts are not covered exhaustively. Ask the
navigator which ones are needed. Do not infer markets, commissions, margin,
risk rules, or production requirements.

## Quality priorities

The [project principles](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/developer_guide/design_principles.md)
prioritize integrity and reliability. The
[conformance contract](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/developer_guide/runtime_conformance.md)
separates objectives, implementation, and limitations: do not turn an
architectural objective into a guarantee about the current runtime.
