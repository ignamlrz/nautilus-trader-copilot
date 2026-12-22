# Controllers

A controller manages actors and strategies during runtime. It is not an engine
or a reason to add dynamic orchestration to every project.
Revision and results: [provenance](provenance.md), [validation](validation.md).

## Public API and evidence

`Controller` is imported from `nautilus_trader.trading`, but its Python
implementation is in the **system** crate, not the trading config binding:
[system/src/python/controller.rs](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/crates/system/src/python/controller.rs#L33-L218).
It extends the data actor and supports Python subclasses.

The component config can derive from `DataActorConfig`. For an importable
configuration, use `ImportableControllerConfig`, available from
`nautilus_trader.config`:
[exports](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/config/__init__.py#L50-L60).
Its constructor takes `controller_path`, `config_path`, and `config`:
[binding](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/crates/trading/src/python/controller.rs#L25-L40).

The trader is bound during registration. Do not call control methods before
then; the binding returns an error if the trader does not exist or is no longer
available.

| Operation | Verified Python contract |
| --- | --- |
| Create actor | `create_actor_from_config(actor_config, start=True)` returns ActorId |
| Create strategy | `create_strategy_from_config(strategy_config, start=True)` returns StrategyId |
| Start/stop actor | `start_actor(actor_id)`, `stop_actor(actor_id)` |
| Remove actor | `remove_actor(actor_id)` |
| Start/stop/remove strategy | `start_strategy(strategy_id)`, `stop_strategy(strategy_id)`, `remove_strategy(strategy_id)` |

The first two signatures and `remove_actor` were checked by introspection of
the `2.0.0rc11` wheel; the start/stop/remove operations in the table were also
introspected there. Do not change `start=True` unless the story's
behavior requires it. Returned IDs are runtime data, not invented names.

## Procedure and questions

Before implementing, agree on which component is created, when, with what
identity, whether it should start immediately, and what stopping/removing it
means. Do not invent recovery or position-exit policies.

1. Define importable consumer modules and verified configurations.
2. Register the controller through the runtime's configuration mechanism.
3. Exercise the lifecycle through the engine, not just by invoking its hooks.
4. Observe the IDs, states, and sequence required by the story.
5. Dispose of the engine and isolate any counters used by fixtures.

## Official testing patterns

[test_backtest_engine_surface.py](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/tests/unit/backtest/test_backtest_engine_surface.py#L621-L792):

- `test_importable_controller_creates_strategy_on_start`: configures an
  importable controller in `BacktestEngineConfig`, runs the engine, and checks
  starts and ID.
- `test_importable_controller_drives_actor_lifecycle_through_id_aliases`:
  checks an explicit sequence and that it does not remove itself.
- `test_importable_controller_drives_strategy_lifecycle`: create, start, stop,
  and remove through the actual controller path.

All three were run with the `2.0.0rc11` wheel. In rc11 the cited range also
contains newer controller tests (string IDs, unsettable fields, start flag)
that were not run. This does not demonstrate all errors, live operations, or
external integrations.

Fixtures are in
[actor.py](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/tests/unit/common/actor.py#L140-L374).
Their `tests.unit.common.actor:...` paths only work upstream. In a consumer
project, use that project's actual modules; do not copy those imports literally.

## Checklist

- The navigator has chosen dynamic orchestration.
- A class derived from the public Controller and actual registration.
- Importable paths from the consumer, not the reference checkout.
- IDs and `start` agreed; cleanup verified.
- The test verifies the required behavior and ordering, not merely the absence
  of an exception.
