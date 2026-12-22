# Messaging styles: choosing how components talk

Decision guide for pair and story. Source:
[message_bus.md](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/message_bus.md)
and the [common stubs](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/common/__init__.pyi).
For a mutable overview, see the current
[Message Bus documentation](https://nautilustrader.io/docs/latest/concepts/message_bus/);
the pinned revision above remains authoritative for this reference.
Evidence level of this file: **source read**, plus the Python API signatures
in the decision table **introspected on the `2.0.0rc11` wheel** and the two
signal-order tests run (see below). Delivery behavior for custom data and
Python topics was not executed. See [provenance](../provenance.md) and
[validation](../validation.md). Lifecycle and registration: [actors/strategies](actors.md).

Do not pick a style for the navigator. Ask the questions below, propose the
option that fits, and wait for approval.

## Questions before choosing

1. Is the payload a market-style value with `ts_event`/`ts_init`, a simple flag, or an arbitrary Python object?
2. Must it be persisted, replayed from a catalog, or sent outside the process?
3. Is there one subscriber or many? Does callback order matter?
4. Does the producer or consumer need to be a native (Rust) component?

## Decision table

| Style | Use for | Payload | Python API (stub) | Receive in | Persistence |
| --- | --- | --- | --- | --- | --- |
| Custom data | Structured trading data: metrics, indicators, greeks | `CustomData(DataType, payload)`; payload exposes `ts_event`, `ts_init` | `publish_data(data_type, data)`, `subscribe_data(data_type, client_id=None, params=None)` | `on_data(data)` | Only with a registered serializable class |
| Signal | Lightweight flags/alerts | One value, **stringified**; handlers read `signal.name`/`signal.value` | `publish_signal(name, value, ts_event=0)`, `subscribe_signal(name='', priority=None)` | `on_signal(signal)` | No |
| Python object | In-process app topics between Python components | Any object, delivered by reference | `publish_message(topic, message)`, `subscribe_topic(topic, handler, priority=0)`, `unsubscribe_topic(topic, handler)` | The handler passed | No; not sent to external storage/transport |
| Rust MessageBus | Native components, typed topics | Typed Rust messages | **Not on the Python surface** | n/a | n/a |

`publish_message` is documented on `DataActor`, `Strategy`, and
`ExecutionAlgorithm`. Components must be registered first.

## Custom data

- Use when consumers need typed fields and timestamps for event ordering. Publication itself does not sort messages.
- Dispatch by comparing `data.data_type` in `on_data`; the payload is `data.data`.
- Persistence needs a registered serializable custom class; check the
  [custom data guide](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/custom_data.md)
  before promising it. Not checked here.
- Do not use it for a single boolean flag; that is a signal.

## Signal

- Use for simple, primitive notifications with no class definition.
- The value becomes a `str`; do not send structures and expect to read them back.
- Differentiate by `signal.name` in `on_signal`. Keep names as constants.
- **Reentry risk:** during a backtest or live run, signal callbacks are
  [queued](actors.md#callback-delivery-during-a-run) and cannot
  reenter an actor; the upstream signal-order tests passed on the rc11 wheel
  inside `engine.run()`. Under synchronous delivery (outside a run), signal
  publication can still reenter an active actor and upstream calls the result
  undefined behavior. Avoid publication cycles in both cases; `subscribe_signal`
  takes a `priority` when relative order between components matters. See
  [validation](../validation.md).
- If a payload needs fields, switch to custom data or a Python object topic.

## Python object topics

- Use for application-owned topics such as `app.risk.limit`. Do not publish on system data/event topics; they carry their own payload types.
- Publish needs a non-empty concrete topic without wildcards. Subscribe patterns accept `*` (zero or more characters) and `?` (exactly one); wildcards cross dots, so `app.risk.*` also matches `app.risk.limit.eu`.
- Subscribe from `on_start` or another callback after registration.
- Delivery is **synchronous**, also during a run when typed handlers are queued; nested publication finishes before the publisher continues. Higher priority runs first; equal priority does not guarantee insertion order, so use distinct priorities when order matters.
- Handlers receive the original object (no copy, no serialization). Treat messages as immutable: do not mutate objects or their containers after publishing.
- A handler exception is logged and delivery continues. It does not make re-entering a running component safe.
- Duplicate subscription (same pattern and callable) is a no-op, even with a new priority; unsubscribe first. Keep a reference to non-bound-method callables to unsubscribe later.
- Stop and resume keep subscriptions; raw topic callbacks can run while stopped. Successful reset or disposal releases them, so subscribe again after reset.
- Patterns that also match signals or custom data log an error per incompatible payload instead of calling the handler.
- Errors: `RuntimeError` (unregistered, disposed, foreign thread, bus unavailable), `ValueError` (invalid topic/pattern), `TypeError` (non-callable), `OverflowError` (priority outside `[0, 4294967295]`).

## Rust MessageBus: limit

Direct bus access is for native runtime components and is **not** part of the
Python actor/strategy surface; `self.msgbus` is not exposed. Do not propose it
for Python stories. If the navigator needs native publish/subscribe, stop and
read [native limits](../native-plugins.md); do not invent an API.

## Shared rules

- Messages are immutable after creation; derived values go in a new message.
- Live data uses `data.<kind>...` topics; replayed/requested data uses `data.pipeline.<kind>...` and does not share live ordering semantics.
- External egress/ingress (streams, encoding, trimming) is configuration of the bus, not a messaging style; it was not researched here. Ask the navigator before touching it.
- A test that calls a callback directly does not prove delivery through the bus. Evidence in this library for direct messaging is limited to source reading; relevant upstream tests to inspect are
  [test_direct_messaging.py](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/tests/unit/test_direct_messaging.py)
  and
  [test_backtest_engine_custom_data.py](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/tests/unit/backtest/test_backtest_engine_custom_data.py).
  They were **not run** for this reference.

## Checklist

- Style approved by the navigator with the reason recorded in the story.
- Topic/signal names defined as constants; no typos by repetition.
- Subscriptions placed where lifecycle (stop/reset) is handled.
- Order dependence resolved with distinct priorities or removed.
- Persistence/transport needs stated before choosing the style.
