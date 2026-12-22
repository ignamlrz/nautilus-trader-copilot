# Live trading: LiveNode, reconciliation, and shutdown

Source:
[live.md](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/live.md),
[configure_live_trading.md](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/how_to/configure_live_trading.md#L40-L423),
the [live stubs](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/live/__init__.pyi#L693-L1010),
and the [rc11 release notes](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/RELEASES.md#L33-L42).
For a mutable overview, see the current
[Live trading documentation](https://nautilustrader.io/docs/latest/concepts/live/);
the pinned revision above remains authoritative for this reference.
Evidence level: **source read**, with the signatures below checked against the
`2.0.0rc11` wheel (runtime plus `.pyi` stubs) and offline construction probes run (configs, a client-less
`LiveNode` built and disposed, never run). Nothing was connected to a venue or
network; no upstream live test was run ([provenance](../provenance.md), [validation](../validation.md)).

> **Warning:** live trading moves real money. The driver **never** runs
> `node.run()`, `node.run_async()`, `builder.build()` with venue clients, an
> instrument loader, or any call that reaches a venue, testnet, or credential
> store unless the navigator explicitly authorizes that specific operation in
> that session. Constructing and inspecting configs offline is the default scope.

## What it is and when it matters

A `LiveNode` runs the same strategy/actor code as a backtest, but adds venue,
transport, timing, persistence, external-activity, and reconciliation behavior a
simulation may not reproduce
([differences](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/live.md#L13-L34)).
Key differences: a transport failure can leave a command outcome **unknown**;
there is no global FIFO across channels/venues; a live loop delivers up to
1,024 callback slots per turn ([callback queueing](callback_queueing.md));
venue reports can include orders created outside the node. Architecture and
environments: [architecture](architecture.md). Venue connectivity: [adapters](adapters.md).
Transport details: [networking](networking.md).

## Lifecycle (source read)

**Rust-only**: `LiveNode::start()` and `run()` share startup: restore cache (if a
backing DB and loading are configured) -> connect data clients and cache instruments
-> connect execution clients -> startup reconciliation (if enabled; otherwise
Wallet reservations are rebuilt directly) -> portfolio init -> Wallet order
reservations -> start trader components ([lifecycle](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/live.md#L73-L103)).
A connection, reconciliation, or trader start failure aborts startup.

Shutdown ([submission recovery](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/live.md#L105-L148)):
during `delay_post_stop` (default 10 s; Python `delay_post_stop_secs`; zero skips it) the node keeps
processing venue evidence; then it records retained submissions still lacking an
outcome and returns an error listing their client order IDs; clients disconnect
even if recovery is incomplete. Submission acknowledgement does **not** prove a
cancel completed or positions are flat: a workflow that must end flat has to
verify at the venue after shutdown.

**rc11: fatal callback errors stop strategies without a market exit.** A
callback-limit failure is fatal for the run; each strategy stops at once (even
with `manage_stop`), `on_stop` runs but commands it sends are discarded, no
`on_market_exit`/`post_market_exit` runs, the grace period and final drain are
skipped, and **orders and positions can remain open at the venue**
([callback limits](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/callback_queueing.md#L253-L299),
[release note](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/RELEASES.md#L34)).
Error strings: `Callback storage limit exceeded` / `Callback chain delivery limit
exceeded`; upstream says Python surfaces them as `RuntimeError` (not reproduced
here). Exposure checks before restart are the navigator's procedure.

`shutdown_on_error=True` turns the first Rust `log::error!` after kernel start
into a normal stop (not a process abort); Python `logging.error(...)` does not
trigger it; upstream says Python `logging` calls are not observed ([shutdown on error](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/live.md#L637-L663)).

### Hosted loops and ownership

- `run()` owns the calling thread (installs signal handlers only on the main
  thread); `run_async()` runs on a host asyncio loop and installs none.
- Capture `node.cache`, `node.portfolio`, `node.handle()` **before** `run_async()`;
  node state access raises during the run. `dispose()` during the run is a no-op.
- `LiveNodeHandle.stop()` is thread-safe and returns immediately.
- **One `LiveNode` per process.** A second build raises while the first exists,
  even after `dispose()`; `del` the old node (and `gc.collect()` if a cycle holds
  it) first. One ASGI worker; no hot reload
  ([hosted loops](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/live.md#L150-L271)).
- A cache database backing is rejected on a host loop, and custom Python clients
  do not support cache database backing in either mode.

## Python API surface (checked on the wheel; runtime plus `.pyi` stubs)

`nautilus_trader.config` re-exports the same classes as `nautilus_trader.live`
(identity checked for the four configs below).

| API | Signature |
| --- | --- |
| `LiveNode.builder` | `(name, trader_id, environment)` -> `LiveNodeBuilder` |
| `LiveNode.build` | `(name, config=None, *, data_factories=None, exec_factories=None)` |
| `LiveNode` methods | `run()`, `run_async()`, `stop()`, `dispose()`, `handle()`, `add_strategy(strategy)`, `add_actor(actor)`, `add_exec_algorithm(exec_algorithm)`, `add_plugin(path, type_name, config=None, sha256=None)` |
| `LiveNodeBuilder` | `add_data_client(name, factory, config, routing=None)`, `add_exec_client(name, factory, config, routing=None)`, `add_simulated_exec_client(name, factory, config)`, `with_reconciliation(reconciliation)`, `with_delay_post_stop_secs(delay_secs)`, `with_exec_engine_config(config)`, `with_timeout_*_secs(timeout_secs)`, `build()` |
| `LiveNodeHandle` | `is_running`, `is_stopping`, `state` (`NodeState`: `IDLE`, `STARTING`, `RUNNING`, `SHUTTING_DOWN`, `STOPPED`), `stop()` |
| `LiveNodeConfig` | `(environment, trader_id, shutdown_on_error, delay_post_stop_secs, exec_engine, queue_monitor, data_clients, exec_clients, …)`; all keywords default `None` in the stub |
| `QueueMonitorConfig` | `(queue_depth_trigger, queue_depth_clear, mean_dispatch_ns_trigger, mean_dispatch_ns_clear)` |
| `RoutingConfig` | `(default=None, venues=None)` |
| `SubmissionRecoveryPolicy` | `RETAIN_UNRESOLVED`, `RESOLVE_LOCALLY` |
| `DataActor`/`Strategy` | `subscribe_socket_state(client_id=None, endpoint=None, priority=None)`, `on_socket_state(event)`, `reconnect_socket(client_id, endpoint)`, `subscribe_queue_state(channel=None, priority=None)`, `on_queue_state(event)` |

`LiveExecutionEngineConfig` reconciliation keywords (`reconciliation_*`,
`inflight_check_*`, `open_check_*`, `position_check_*`, `submission_recovery_policy`,
`purge_*`) all default `None` in the signature; the full list is in the stub.
Resolved values observed on an empty config: `reconciliation=True`,
`inflight_check_interval_ms=2000`, `open_check_lookback_mins=60`,
`open_check_interval_secs=None`, `position_check_interval_secs=None`,
`submission_recovery_policy=RETAIN_UNRESOLVED`. These are observations, not
recommendations; semantics live in the pinned
[reconciliation guide](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/execution/reconciliation.md).

## Examples

Construct node and engine configs offline. Executed on the 2.0.0rc11 wheel.

```python
from nautilus_trader.live import (
    LiveExecutionEngineConfig, LiveNodeConfig, QueueMonitorConfig,
    RoutingConfig, SubmissionRecoveryPolicy,
)

# Every value below is a placeholder chosen by the navigator, not a recommendation.
exec_engine = LiveExecutionEngineConfig(
    reconciliation=True,
    reconciliation_lookback_mins=None,
    reconciliation_instrument_ids=None,
    open_check_interval_secs=None,
    position_check_interval_secs=None,
    submission_recovery_policy=SubmissionRecoveryPolicy.RETAIN_UNRESOLVED,
)
config = LiveNodeConfig(
    shutdown_on_error=True,
    delay_post_stop_secs=10.0,
    exec_engine=exec_engine,
    queue_monitor=QueueMonitorConfig(
        queue_depth_trigger=1_000, queue_depth_clear=500,
        mean_dispatch_ns_trigger=250_000, mean_dispatch_ns_clear=150_000,
    ),
)
print(config.exec_engine.submission_recovery_policy)  # RETAIN_UNRESOLVED
print(RoutingConfig(venues=["BINANCE"]).venues)        # ['BINANCE']
```

Build a client-less node, inspect it, prove the one-node guard, dispose. It is
never run. Executed on the 2.0.0rc11 wheel.

```python
from nautilus_trader.common import Environment
from nautilus_trader.live import LiveNode
from nautilus_trader.model import TraderId

node = (
    LiveNode.builder("OFFLINE-NODE", TraderId.from_str("TESTER-001"), Environment.SANDBOX)
    .with_reconciliation(True)
    .with_delay_post_stop_secs(0)
    .build()
)
handle = node.handle()
print(node.environment, handle.state, handle.is_running)  # SANDBOX NodeState.IDLE False
try:
    LiveNode.builder("SECOND", TraderId.from_str("TESTER-002"), Environment.SANDBOX).build()
except RuntimeError as e:
    print(e)  # A LiveNode already exists or is being built in this process. ...
node.dispose()
del node, handle
```

Not executed: `node.run()` / `await node.run_async()` and the upstream hosted
loop sketch, because they start the live runtime; with venue clients they would
connect and could trade.

## rc11 changes relevant here

| Change | What was checked |
| --- | --- |
| Fatal callback errors stop strategies without a market exit | Source read (above). Not reproduced. |
| Python components reject direct **Rust** lifecycle/state/market-exit/order-list calls; use the trader, controller, or component registry ([release note](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/RELEASES.md#L39), [`direct_call_error`](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/crates/common/src/python/entry.rs#L68-L83)) | Source read (Rust trait-level). Python-side call behavior not probed in this review; prefer node/`Trader`-owned lifecycle. |
| Built-in Redis ingress rejects `AccountState` ([message bus](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/message_bus.md#L380-L386)) | Source read. A custom ingress must authorize the publisher per account. See [messaging](message_bus.md). Not executed (needs Redis). |
| `NO_PROXY` CIDR parsing changed | See [networking](networking.md). |

## Questions for the navigator

- Is a live or sandbox operation authorized now, for which venue/account, and
  which exact command may the driver run? (Default: none.)
- Startup reconciliation on or off; lookback; which instruments; external-order
  filtering; submission recovery policy?
- Which continuous checks (in-flight, open, position, own-book audit) and purge
  intervals, if any? The upstream "recommended" values are not policy here.
- `shutdown_on_error`, `delay_post_stop_secs`, queue-monitor thresholds, and what
  the application does on `Backlogged`/`Slow` or socket `DISCONNECTED`?
- Procedure after a fatal callback failure or unresolved-submission shutdown
  error: who checks venue exposure, how?
- `run()` vs `run_async()`; who owns signals; cache database backing?

## Pitfalls

- `LiveNodeConfig()` resolves `environment` to `LIVE` and `trader_id` to
  `TRADER-001` when omitted (verified on the wheel); set both deliberately.
- Queue thresholds with clear >= trigger: `QueueMonitorConfig(...)` and
  `LiveNodeConfig(...)` construct without error; `LiveNode.build` rejects them
  with `multiple config validation errors` (verified on the wheel). Validate
  before deployment by building the node offline.
- Runner queues are unbounded and do not throttle, coalesce, or halt on their own.
- `SocketState.CONNECTED` means transport availability, not auth/subscription
  recovery; a disconnect does not resolve in-flight commands.
- `reconnect_socket` is fire-and-observe: success means queued, not recovered.
- Multiple clients per venue do not isolate accounts end to end.
- `LiveNodeConfig` accepts `data_clients`/`exec_clients` dicts (used with
  `LiveNode.build(..., data_factories=...)`), but the how-to registers clients
  through `LiveNode.builder(...)`; the dict path was not exercised.
- Do not run live nodes in notebooks (upstream warning).

## Checklist

- [ ] Navigator authorization recorded for any operation beyond offline config.
- [ ] Environment, trader ID, reconciliation, recovery, and purge fields set by the navigator.
- [ ] Config built and validated offline (`LiveNode.build` for queue thresholds).
- [ ] Shutdown/exposure procedure agreed, including fatal callback failures.
- [ ] Socket/queue state handling decided; see [actors](actors.md).
- [ ] Single node per process; disposal on the owning thread.
