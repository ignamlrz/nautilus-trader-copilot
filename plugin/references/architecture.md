# NautilusTrader v2 map

General overview for backlog/story and reference router for pair.
Source: [pinned local architecture](https://github.com/nautechsystems/nautilus_trader/blob/2aae16233e8a9420bfe34f47c95fab548f2be171/docs/concepts/architecture.md#L1-L205).
Revision, artifact, and limits: [provenance](provenance.md).

## Modelo mental

Python configures and composes components; the Rust/PyO3 core implements the
runtime. The kernel coordinates engines, cache, portfolio, trader, and
messaging. Data reaches the DataEngine; subscriptions and requests determine
how it reaches components. Strategies issue commands subject to risk and
execution; events update state. A command accepted locally is not equivalent
to an operation confirmed by a venue.

| Component | Responsibility | Reference for pair |
| --- | --- | --- |
| DataActor | Data, events, and lifecycle; no order management | [Actors/strategies](actors-strategies.md) |
| Strategy | Trading behavior, commands, and order/position events | [Actors/strategies](actors-strategies.md) |
| Controller | Create and control registered actors/strategies | [Controllers](controllers.md) |
| Indicator | Incremental calculation, inputs, warm-up, and reset | [Indicators](indicators.md) |
| DataEngine | Requests, subscriptions, and data distribution | Map of sources below |
| RiskEngine / ExecutionEngine | Validation, commands, state, and execution | Map of sources below |
| Cache / Portfolio | Queryable state and derived calculations | Map of sources below |
| BacktestEngine / BacktestNode | Simulation and execution orchestration | [Testing](python-testing.md) |
| Native plugin | Rust artifact and ABI contract, not a Copilot plugin | [Native limits](native-plugins.md) |

Backtest uses historical data and simulated execution. Sandbox uses real-time
data and simulated execution. Live connects to venues. Sharing components does
not make failures, timing, and results equivalent across these environments.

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
| Data and requests | [data](https://github.com/nautechsystems/nautilus_trader/tree/2aae16233e8a9420bfe34f47c95fab548f2be171/docs/concepts/data) | `crates/data/`, `python/tests/unit/data/` |
| Messages and signals | [message_bus.md](https://github.com/nautechsystems/nautilus_trader/blob/2aae16233e8a9420bfe34f47c95fab548f2be171/docs/concepts/message_bus.md) | `crates/common/src/python/actor.rs`, `python/tests/unit/test_direct_messaging.py` |
| Backtests and data | [backtesting](https://github.com/nautechsystems/nautilus_trader/tree/2aae16233e8a9420bfe34f47c95fab548f2be171/docs/concepts/backtesting) | `crates/backtest/src/python/`, `python/tests/unit/backtest/` |
| Execution | [execution](https://github.com/nautechsystems/nautilus_trader/tree/2aae16233e8a9420bfe34f47c95fab548f2be171/docs/concepts/execution) | `crates/execution/`, `python/tests/unit/execution/` |
| Execution algorithms | [Python tests](https://github.com/nautechsystems/nautilus_trader/blob/2aae16233e8a9420bfe34f47c95fab548f2be171/python/tests/unit/backtest/test_backtest_engine_exec_algorithms.py) | `crates/trading/src/python/algorithm.rs` |
| Cache and portfolio | [cache.md](https://github.com/nautechsystems/nautilus_trader/blob/2aae16233e8a9420bfe34f47c95fab548f2be171/docs/concepts/cache.md) | `python/tests/unit/common/`, `python/tests/unit/portfolio/` |
| Persistence | [persistence tests](https://github.com/nautechsystems/nautilus_trader/tree/2aae16233e8a9420bfe34f47c95fab548f2be171/python/tests/persistence) | `crates/persistence/`, `python/tests/unit/persistence/` |

Adapters and venue-specific contracts are not covered exhaustively. Ask the
navigator which ones are needed. Do not infer markets, commissions, margin,
risk rules, or production requirements.

## Quality priorities

The [project principles](https://github.com/nautechsystems/nautilus_trader/blob/2aae16233e8a9420bfe34f47c95fab548f2be171/docs/developer_guide/design_principles.md)
prioritize integrity and reliability. The
[conformance contract](https://github.com/nautechsystems/nautilus_trader/blob/2aae16233e8a9420bfe34f47c95fab548f2be171/docs/developer_guide/runtime_conformance.md)
separates objectives, implementation, and limitations: do not turn an
architectural objective into a guarantee about the current runtime.
