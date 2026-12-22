# Actors and strategies: verified v2 contracts

Based on [actors](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/actors.md),
the [DataActor binding](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/crates/common/src/python/actor.rs),
and the [Strategy binding](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/crates/trading/src/python/strategy.rs).
Execution status: [validation](../validation.md).

## Imports and selection

| Use | Public import |
| --- | --- |
| Data actor | `from nautilus_trader.common import DataActor` |
| Actor config | `from nautilus_trader.config import DataActorConfig` |
| Strategy | `from nautilus_trader.trading import Strategy` |
| Strategy config | `from nautilus_trader.config import StrategyConfig` |
| Bars and types | `from nautilus_trader.model import Bar, BarType` |

[Config exports](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/config/__init__.py#L23-L60).
Do not use the private `_libnautilus` module in consumer code.
A strategy is not automatically needed when processing data only.
If orders are managed, do not assign that responsibility to `DataActor`.
The navigator decides how components are separated.

## Configuration and registration

The `DataActorConfig` constructor accepts `actor_id`, `log_events`, `log_commands`,
and additional keywords in its
[actor.rs:108-124](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/crates/common/src/python/actor.rs#L108-L124).
For additional Python fields, the official pattern uses a keyword-only `__init__`,
`**_kwargs`, and `super().__init__()` without arguments. Do not reuse base names
or assume that a class annotation creates a configured field.

The actor receives the configuration and keeps state on the instance. The
binding retains the Python object and supports `super().__init__(config)`:
[constructor](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/crates/common/src/python/actor.rs#L1083-L1124).
Do not assume actor and strategy configs have identical signatures; check
`StrategyConfig` and its identity fields separately.

Register the component before accessing cache/clock and runtime services, for
example with `BacktestEngine.add_actor` or `add_strategy` in a test. Registering
duplicate IDs is an error, not a request to overwrite. Do not extrapolate actor
ID rules to strategies.

## Data and lifecycle

Signatures introspected on the `2.0.0rc11` wheel (`self` omitted):

| Method | Parameters |
| --- | --- |
| `subscribe_bars` / `unsubscribe_bars` | `bar_type, client_id=None, params=None` |
| `subscribe_signal` | `name='', priority=None` |
| `publish_signal` | `name, value, ts_event=0` |
| `on_bar` | `bar` |
| `on_signal` | `signal` |

Bar bindings:
[subscription](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/crates/common/src/python/actor.rs#L1762-L1777),
[unsubscription](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/crates/common/src/python/actor.rs#L2184-L2199).
Choosing between signals, custom data, and Python topics: [messaging](message_bus.md).
The default timestamp is part of a signature, not a recommendation to use zero
time in trading logic.

`on_start` is the usual subscription point. `on_stop` releases owned resources.
`on_resume` and `on_reset` require considering state and retained subscriptions;
do not assume that resume repeats start or that stop cancels everything. The
[lifecycle guide](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/actors.md#L72-L104)
documents releasing retained subscriptions after a successful reset. Define
with the navigator what state is preserved and verify the lifecycle in use.

Historical requests and subscribed updates are not interchangeable. Find the
corresponding operation and callback before implementing them.
In this revision, Python historical request methods accept an optional
`callback` (for example `request_bars(..., callback=None)`), and actors and
strategies expose `request_join(request_ids, callback=None, request_id=None)`,
`is_pending_request(request_id)`, `has_pending_requests()`, and
`pending_requests()` (signatures introspected on the wheel). The
[actor guide](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/actors.md#L489-L528)
documents that the callback receives only the request ID, runs once at
terminal success or failure after `on_data_response`, and that a join
coordinates completion without merging data. Behavior was source read, not
executed; inspect `failure_reason` in `on_data_response`.

## Callback delivery during a run

During a backtest `run()`/`end()` or a live node run, actor, strategy, and
execution-algorithm callbacks are **queued** and delivered at boundary points
in publication order; a handler runs to completion before the next callback
starts. Outside a run, and for `subscribe_topic` handlers and timer
`callback`s, delivery is synchronous. A handler reads the cache as it stands
when it runs: never behind its event, but possibly **ahead** of it. Use the
event payload for what the event did (for example `event.last_qty`) and the
cache for current state. Components with equal priority, including every
quote/trade/bar subscriber, have no guaranteed relative order. Queue limit
failures are fatal for the run and stop strategies without a market exit.
Source: [callback queueing](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/callback_queueing.md)
(source read; scenarios not executed). Do not design logic that depends on
reading an intermediate order status from the cache.

## Strategy orders

Order submission and cancellation are covered in [strategies](strategies.md).
Actors have no order management; do not add it here.

## Official tests to guide implementation

| Test/path | What it demonstrates |
| --- | --- |
| [test_actor.py:420-463](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/tests/unit/common/test_actor.py#L420-L463) | Identity by class/config and registration |
| [test_actor.py:651-733](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/tests/unit/common/test_actor.py#L651-L733) | Contracts before registration and callbacks invoked directly |
| [test_trading.py:2534-2583](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/tests/unit/trading/test_trading.py#L2534-L2583) | Signatures/objects and overrides, not delivery through the bus |
| [test_actor.py:1501-1549](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/tests/unit/common/test_actor.py#L1501-L1549) | During `engine.run()`, the outer signal reaches all recipients before the nested one; both variants passed on the wheel |

Official example:
[signal_reentrancy.py](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/examples/backtest/signal_reentrancy.py).
In rc8 these order tests were `xfail(run=False)`; in rc11 they are ordinary
tests and passed. That evidence covers queued delivery inside a backtest run
only. Under synchronous delivery (outside a run, for example a signal
published between streaming batches), publication can still reenter an
active actor; the borrow-conflict test in the same file shows nested entry in
that path. Avoid publication cycles regardless. This file is a research
reference, not a dependency that consumers need in their repository.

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
