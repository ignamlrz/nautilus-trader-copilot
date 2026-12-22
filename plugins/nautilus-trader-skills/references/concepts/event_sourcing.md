# Event sourcing: event store, replay, verification (Rust-only)

Source:
[event_sourcing.md](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/event_sourcing.md),
the pinned [`nautilus-event-store` README](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/crates/event_store/README.md),
[`EventStoreConfig`](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/crates/system/src/event_store.rs#L247-L293),
the Rust [`LiveNodeConfig.event_store`](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/crates/live/src/node/config.rs#L819-L824)
field and [`LiveNodeBuilder::with_event_store`](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/crates/live/src/node/builder.rs#L378-L394),
and the Python [`LiveNodeConfig` binding](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/crates/live/src/python/config.rs#L1223).
For a mutable overview, see the current
[Event Sourcing documentation](https://nautilustrader.io/docs/latest/concepts/event_sourcing/);
the pinned revision remains authoritative for this reference.
Evidence level: **source read**; the absence of a Python surface was
**checked on the `2.0.0rc11` wheel** (probe below). No capture, replay or
verifier was run ([provenance](../provenance.md), [validation](../validation.md)).

## Python status: no API in this revision

Everything on this page is **Rust-only** for v2.0.0rc11. The Python
`LiveNodeConfig` binding hard-codes `event_store: None`, the Python config
signatures have no `event_store` parameter, and the wheel exports no
event-store type. The upstream page itself calls the API surface "still
evolving" and treats the page as a design contract. Do not plan Python stories
around capture, replay, or the verifier; if the navigator needs audit/replay,
that is a Rust (or future-revision) decision to research first.

Probe, executed on the 2.0.0rc11 wheel:

```python
import importlib, inspect, pkgutil
import nautilus_trader
from nautilus_trader.backtest import BacktestEngineConfig
from nautilus_trader.live import LiveNodeConfig

for cfg in (LiveNodeConfig, BacktestEngineConfig):
    params = inspect.signature(cfg).parameters
    print(cfg.__name__, "event_store" in params, "load_state" in params)

hits = []
for mod in pkgutil.iter_modules(nautilus_trader.__path__):
    try:
        m = importlib.import_module(f"nautilus_trader.{mod.name}")
    except Exception:
        continue
    hits += [f"{mod.name}.{n}" for n in dir(m) if "eventstore" in n.lower() or "event_store" in n.lower()]
print("event-store exports:", hits)
```

Output: `LiveNodeConfig False True`, `BacktestEngineConfig False True`,
`event-store exports: []`. Python state persistence remains the cache database
and `on_save`/`on_load` ([cache](cache.md), [strategies](strategies.md)).

## Concepts (for reading Rust or design discussions)

| Term | Meaning |
| --- | --- |
| Run | One kernel session for one instance, binary, config; one `redb` file `<base>/<instance_id>/<run_id>.redb` |
| Entry | One captured message + `seq`, `ts_init`, `ts_publish`, `topic`, `payload_type`, `payload`, `headers`, `entry_hash` |
| `seq` | Per-run replay order; timestamps never override it |
| High-watermark | Largest durably acknowledged `seq` |
| Snapshot anchor | High-watermark + cache-owned `blob_ref`/`content_hash` |
| Run status | `Running`, `Ended`, `CrashedRecovered`, `Quarantined` |

Principles ([L1-L21](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/event_sourcing.md#L1-L21)):
the event store is the durable authority for state-affecting history; the
cache is a write-through projection; market data stays in the data catalog.

- **Captured** ([L46-L72](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/event_sourcing.md#L46-L72)):
  execution and data-subscription commands, fired time events, order/position/account
  events, raw venue reports and reconciliation outputs, data responses,
  `InstrumentClose`, `RunStarted`/`RunEnded`. Streamed market data is not.
- **Capture is asynchronous** at the message-bus dispatch boundary, deduplicated
  per message identity. On backpressure past `halt_threshold` or a commit
  failure the writer halts; **the run continues uncaptured** and nothing stops
  the trader. The next boot's recovery sweep seals the run.
- **Correlation headers are mostly empty**: only data requests/responses carry
  populated headers; trading commands leave `correlation_id`/`causation_id`
  unset; events and reports have no extractor ([L173-L213](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/event_sourcing.md#L173-L213)).
- **Recovery sealing** of `Running` predecessors: empty or clean tail without
  `RunEnded` -> `CrashedRecovered` (eligible parent); clean with `RunEnded` ->
  `Ended`; hash/gap/structural failure -> `Quarantined`.
- **Cache replay** via `EventStoreConfig.replay_from_run_id` requires
  `load_state=true`, rejects quarantined runs, is state-only (no bus publish,
  no strategy code, no venue queries, no reconciliation, no clock re-arm) and
  skips engines/clients/startup ([L364-L399](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/event_sourcing.md#L364-L399)).
- **Live restart** still uses snapshot-plus-reconcile, not event-store recovery.
- **Data marker sidecar** (opt-in `data_markers`) records observed delivery
  order in `<run_id>.markers.redb`; it may drop markers under load (recorded as
  gaps) and does not prove venue order.
- **Retention planner** (`Full`, `Bounded { keep_last }`, `SnapshotAnchored`)
  is non-destructive and never loads snapshot blobs.
- **Verifier** (`cargo run -p nautilus-event-store --bin verify -- <run.redb>`;
  exit 0 clean, 1 corrupt/aborted, 2 cannot open) is read-only and
  process-isolated. A `clean` verdict proves structural integrity only, not
  restorability or capture completeness ([L547-L633](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/event_sourcing.md#L547-L633)).
- Relationship to [DST](dst.md): the event store supplies input history; DST
  controls scheduling, time, and randomness.

Rust `EventStoreConfig` defaults (source read, not policy): `channel_capacity`
10,000, `max_batch_entries` 100, `max_batch_latency` 5 ms, `halt_threshold`
250 ms, `run_started_timeout` 5 s, `data_markers` off. Setting
a Rust `LiveNodeConfig.event_store` set without `LiveNodeBuilder::with_event_store(...)`
fails the node build ([builder.rs#L584-L589](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/crates/live/src/node/builder.rs#L584-L589)).
Python cannot reach this path, since its binding hard-codes `event_store: None`.

## Doc-vs-source notes

- The upstream page links the crate README and docs.rs on the mutable `develop`
  branch as "the API reference"; use the pinned README above for rc11.
- The page presents the design contract; header propagation and coverage are
  explicitly incomplete. Do not describe captured runs by the diagrams.

## Questions for the navigator

- Is audit/replay a real requirement for this story, given there is no Python API in rc11?
- If yes: Rust implementation, a later revision, or the cache database + `on_save`/`on_load` instead?
- Who owns run-file retention, quarantine and verification in operations?

## Pitfalls

- Assuming the event store is configurable from Python (`LiveNodeConfig`/kernel configs).
- Treating a writer halt as stopping trading; the run continues uncaptured.
- Treating `clean` verifier output as proof that a snapshot can be restored.
- Expecting cache replay to rerun strategies or reconcile with a venue.
- Relying on `correlation_id`/`causation_id` in captured entries.

## Checklist

- [ ] Navigator acknowledged event sourcing is Rust-only in rc11.
- [ ] Any audit/replay need routed to an explicit Rust or revision decision.
- [ ] No Python code or tests reference event-store types.
