# Cache: shared state and queries

Source:
[cache.md](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/cache.md)
and the [common stubs](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/common/__init__.pyi#L75-L443).
For a mutable overview, see the current
[Cache documentation](https://nautilustrader.io/docs/latest/concepts/cache/);
the pinned revision above remains authoritative for this reference.
Evidence level: **source read**, with the query signatures below
**introspected on the `2.0.0rc11` wheel** and one `add`/`get` probe run; no
upstream cache test was run ([provenance](../provenance.md), [validation](../validation.md)).
For passing messages between components use [messaging](message_bus.md).

## What it is

The in-memory store for trading state and recent market data. Engines write to
it as events are processed; actors and strategies read it through `self.cache`
after [registration](actors.md). Python is the configuration/composition layer; do not assume access outside a registered component.

| Holds | Notes |
| --- | --- |
| Quotes, trades, bars, order books, prices | Bounded history; capacities are configuration. Each bar type has its own capacity. |
| Orders, positions, accounts, instruments | Kept until purged or reset. |
| Raw bytes under string keys | Application data via `add`/`get`; not a general database. |

## Timing

The cache changes when the **engine processes** an event, not when an adapter
receives it. For quotes, trades, and bars the DataEngine tries to write to the
cache before publishing, so after a successful write the latest value is
available in the handler. Book deltas/depth are published directly; current
book state is maintained separately. Do not assume equivalent timing in
backtest, sandbox, and live.

During a run, callbacks are queued: a handler reads the cache as it stands
when the handler runs, which is never behind its event but can already hold
**later** events (for example, `on_order_accepted` finding the order
`FILLED`). Use the event payload for what the event did and the cache for
current state. See
[callback delivery](actors.md#callback-delivery-during-a-run).

## Query signatures (introspected on the wheel)

| Method | Parameters | Returns |
| --- | --- | --- |
| `bar` | `bar_type, index=0` | `Bar` or `None` (0 = most recent) |
| `order_book` | `instrument_id` | `OrderBook` or `None` |
| `order` / `position` | `client_order_id` / `position_id` | object or `None` |
| `orders_open` / `positions_open` | `venue=None, instrument_id=None, strategy_id=None, account_id=None, side=None` | collection |
| `instrument` | `instrument_id` | object or `None` |
| `add` / `get` | `key, value` / `key` | see discrepancy below |
| `purge_order`, `purge_position` | one identifier, `purge_from_database=False` | `None` |
| `purge_instrument` | `instrument_id` | `None` |
| `purge_closed_orders`, `purge_closed_positions` | `ts_now, buffer_secs=0, purge_from_database=False` | `None` |
| `purge_account_events` | `ts_now, lookback_secs=0, purge_from_database=False` | `None` |

`quote`/`trade` take `instrument_id, index=0`; `price` takes
`instrument_id, price_type`. Purges change memory only unless
`purge_from_database=True`; do not enable database deletion without the
navigator's decision.
Always handle `None`; do not assume data exists before it is subscribed and processed.

## Discrepancy: bytes vs integer sequence

The documentation shows `cache.add(key, b"...")` and `cache.get(key)` returning
`bytes | None`. The stub declares `add(key, value: Sequence[int])` and
`get(key) -> list[int] | None`. On the rc11 wheel, a registered actor's
`cache.add("k", b"abc")` followed by `cache.get("k")` returned `bytes`
(`b'abc'`), and a missing key returned `None`. Treat `bytes` as the observed
runtime type for that wheel, not as a guarantee for other builds; the stub
remains inaccurate for type checkers.

## Cache vs Portfolio vs strategy variables

- **Cache**: execution objects and bounded recent data; local changes (e.g. an order initialized before submission) apply immediately; external events when processed.
- **Portfolio**: aggregates exposure/accounts from cached state and prices (e.g. `net_exposure`).
- **Strategy/actor variables**: private typed working state; not shared, not persisted automatically.
- Cache byte entries are shared among components and survive one strategy's reset, but a cache or execution-engine reset clears them. Persistence needs a configured backing database and completed writes; process-restart state uses `on_save`/`on_load`, which this file did not research.

## Purging

Targeted purges refuse active entities (open orders/positions, instruments
with non-terminal orders). Bulk purges exist for closed orders/positions and
account events. In live trading they run only if the intervals in
`LiveExecutionEngineConfig` are set; defaults disable them. Instrument purge has
no automatic loop: the owning component decides. Choose intervals with the
navigator; do not copy the documentation's example values as policy.

## Pitfalls

- Reading before registration or before any data was processed.
- Inferring what an event did from cached state; the cache can be ahead of the event.
- Treating the cache as a database or as the place for large datasets.
- Mutating returned objects and assuming the cache is unchanged.
- Assuming cached state survives reset, restart, or purge.
- Using cache bytes to pass events between components; use [messaging](message_bus.md).
- Configuring capacity or backing database without the navigator's decision.
