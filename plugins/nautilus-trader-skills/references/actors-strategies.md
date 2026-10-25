# Actors and strategies: verified v2 contracts

Based on [actors](https://github.com/nautechsystems/nautilus_trader/blob/224ed24dbc1e98f4779a93592a7c7c8e49fafd85/docs/concepts/actors.md),
the [DataActor binding](https://github.com/nautechsystems/nautilus_trader/blob/224ed24dbc1e98f4779a93592a7c7c8e49fafd85/crates/common/src/python/actor.rs),
and the [Strategy binding](https://github.com/nautechsystems/nautilus_trader/blob/224ed24dbc1e98f4779a93592a7c7c8e49fafd85/crates/trading/src/python/strategy.rs).
Execution status: [validation](validation.md).

## Imports and selection

| Use | Public import |
| --- | --- |
| Data actor | `from nautilus_trader.common import DataActor` |
| Actor config | `from nautilus_trader.config import DataActorConfig` |
| Strategy | `from nautilus_trader.trading import Strategy` |
| Strategy config | `from nautilus_trader.config import StrategyConfig` |
| Bars and types | `from nautilus_trader.model import Bar, BarType` |

[Config exports](https://github.com/nautechsystems/nautilus_trader/blob/224ed24dbc1e98f4779a93592a7c7c8e49fafd85/python/nautilus_trader/config/__init__.py#L23-L60).
Do not use the private `_libnautilus` module in consumer code.
A strategy is not automatically needed when processing data only.
If orders are managed, do not assign that responsibility to `DataActor`.
The navigator decides how components are separated.

## Configuration and registration

The `DataActorConfig` constructor accepts `actor_id`, `log_events`, `log_commands`,
and additional keywords in its
[actor.rs:98-113](https://github.com/nautechsystems/nautilus_trader/blob/224ed24dbc1e98f4779a93592a7c7c8e49fafd85/crates/common/src/python/actor.rs#L98-L113).
For additional Python fields, the official pattern uses a keyword-only `__init__`,
`**_kwargs`, and `super().__init__()` without arguments. Do not reuse base names
or assume that a class annotation creates a configured field.

The actor receives the configuration and keeps state on the instance. The
binding retains the Python object and supports `super().__init__(config)`:
[constructor](https://github.com/nautechsystems/nautilus_trader/blob/224ed24dbc1e98f4779a93592a7c7c8e49fafd85/crates/common/src/python/actor.rs#L1348-L1391).
Do not assume actor and strategy configs have identical signatures; check
`StrategyConfig` and its identity fields separately.

Register the component before accessing cache/clock and runtime services, for
example with `BacktestEngine.add_actor` or `add_strategy` in a test. Registering
duplicate IDs is an error, not a request to overwrite. Do not extrapolate actor
ID rules to strategies.

## Data and lifecycle

Signatures introspected in the previous revision's wheel (`self` omitted);
the current source revision's Python signatures were not introspected:

| Method | Parameters |
| --- | --- |
| `subscribe_bars` / `unsubscribe_bars` | `bar_type, client_id=None, params=None` |
| `subscribe_signal` | `name='', priority=None` |
| `publish_signal` | `name, value, ts_event=0` |
| `on_bar` | `bar` |
| `on_signal` | `signal` |

Bar bindings:
[subscription](https://github.com/nautechsystems/nautilus_trader/blob/224ed24dbc1e98f4779a93592a7c7c8e49fafd85/crates/common/src/python/actor.rs#L2011-L2026),
[unsubscription](https://github.com/nautechsystems/nautilus_trader/blob/224ed24dbc1e98f4779a93592a7c7c8e49fafd85/crates/common/src/python/actor.rs#L2392-L2407).
Choosing between signals, custom data, and Python topics: [messaging](messaging.md).
The default timestamp is part of a signature, not a recommendation to use zero
time in trading logic.

`on_start` is the usual subscription point. `on_stop` releases owned resources.
`on_resume` and `on_reset` require considering state and retained subscriptions;
do not assume that resume repeats start or that stop cancels everything. The
[lifecycle guide](https://github.com/nautechsystems/nautilus_trader/blob/224ed24dbc1e98f4779a93592a7c7c8e49fafd85/docs/concepts/actors.md#L72-L104)
documents releasing retained subscriptions after a successful reset. Define
with the navigator what state is preserved and verify the lifecycle in use.

Historical requests and subscribed updates are not interchangeable. Find the
corresponding operation and callback before implementing them.
The pinned actor guide also describes Rust-only completion groups; it states
that these have no Python binding and therefore add no Python actor contract.

## Strategy orders

Inspected signatures, not trading recipes:

- `submit_order(order, position_id=None, client_id=None, params=None)`.
- `cancel_all_orders(instrument_id, order_side=None, client_id=None,
  strategy_only=True, params=None)`.

Do not choose an order, quantity, side, account, price, slippage, or risk policy.
The existence of `submit_order` does not mean that constructing an order proves
fills. An execution story requires agreement on a simulated venue, data, and
expected events; consult relevant backtest/execution tests before writing it.

## Official tests to guide implementation

| Test/path | What it demonstrates |
| --- | --- |
| [test_actor.py:404-447](https://github.com/nautechsystems/nautilus_trader/blob/224ed24dbc1e98f4779a93592a7c7c8e49fafd85/python/tests/unit/common/test_actor.py#L404-L447) | Identity by class/config and registration |
| [test_actor.py:635-717](https://github.com/nautechsystems/nautilus_trader/blob/224ed24dbc1e98f4779a93592a7c7c8e49fafd85/python/tests/unit/common/test_actor.py#L635-L717) | Contracts before registration and callbacks invoked directly |
| [test_trading.py:2477-2526](https://github.com/nautechsystems/nautilus_trader/blob/224ed24dbc1e98f4779a93592a7c7c8e49fafd85/python/tests/unit/trading/test_trading.py#L2477-L2526) | Signatures/objects and overrides, not delivery through the bus |
| [test_actor.py:1479-1534](https://github.com/nautechsystems/nautilus_trader/blob/224ed24dbc1e98f4779a93592a7c7c8e49fafd85/python/tests/unit/common/test_actor.py#L1479-L1534) | Reentrant-order specification, marked `xfail(run=False)`; does not demonstrate achieved behavior |

Official example:
[signal_reentrancy.py](https://github.com/nautechsystems/nautilus_trader/blob/224ed24dbc1e98f4779a93592a7c7c8e49fafd85/examples/backtest/signal_reentrancy.py).
It exposes reentrancy; do not make its publication order a universal
requirement. Both order-test variants are disabled upstream with
`xfail(run=False)`. Do not claim a guaranteed canonical order or count them as
successfully executed tests. This file is a research reference, not a
dependency that consumers need in their repository.

## Errors and checklist

- Do not access services before registration or use duplicate IDs.
- Do not accidentally share mutable state between instances.
- Do not confuse a correct signature, a manually invoked callback, and an
  actually delivered flow.
- Do not add orders or a strategy if only data processing was approved.
- Verify start/stop/reset according to the story; counting events does not prove
  their order.
- Check data precision and that timestamps represent what was agreed.
- Reference uncovered APIs only after researching them; do not fill gaps by analogy.
