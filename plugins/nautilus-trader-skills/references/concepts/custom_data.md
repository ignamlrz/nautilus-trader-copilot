# Custom data: DataType, CustomData, registration

Source:
[custom_data.md](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/custom_data.md),
the [custom data section of data/index.md](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/data/index.md#L689-L833),
the [model stubs](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/model/__init__.pyi#L1913-L1941),
[`customdataclass`](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/model/custom.py#L31-L168),
[`DataType` equality](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/crates/model/src/data/data_type.rs#L601-L605), and
[custom subscription topics](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/crates/common/src/msgbus/switchboard.rs#L786-L796).
For a mutable overview, see the current
[Custom Data documentation](https://nautilustrader.io/docs/latest/concepts/custom_data/);
the pinned revision above remains authoritative for this reference.
Evidence level: **source read**, with signatures **introspected on the
`2.0.0rc11` wheel** and two examples **executed** (backtest routing and JSON
round trip); catalog/Arrow persistence, Redis/PostgreSQL, and live delivery
were **not executed**; no upstream test was run
([provenance](../provenance.md), [validation](../validation.md)).
Messaging choices are in [messaging](message_bus.md); cache byte storage in [cache](cache.md).

## What it is / when it matters

Application-specific payloads (signals, scores, external feeds) that travel
through the same DataEngine, message bus, cache, and catalog as built-in data.
Two authoring modes converge on one Python wrapper
([High-level model](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/custom_data.md#L25-L35)):

| Mode | Authoring | Registration | Encode/decode |
| --- | --- | --- | --- |
| Pure Python | Class with timestamps, JSON and Arrow callbacks, or `@customdataclass` | `register_custom_data_class(cls)` | Python callbacks under the GIL; Arrow via C FFI |
| Same-binary Rust | `#[custom_data]`, `#[arrow_custom_data]` — **Rust-only** | `ensure_custom_data_registered::<T>()` — **Rust-only** | Native Rust |

For Python users, the Rust mode matters only when a PyO3-exposed Rust type
(e.g. `YieldCurve`) already owns a type name: registering a different class
under it raises `ValueError`
([precedence](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/custom_data.md#L212-L223)).

## Key semantics

- `CustomData(data_type, data)`: `DataType` first. `ts_event`/`ts_init` are
  read from the payload (UNIX ns). `__eq__` compares `DataType` and payload;
  instances are **unhashable** (verified: `TypeError`).
- `DataType(type_name, metadata=None, identifier=None)`; `metadata` must not
  contain the reserved key `identifier`. `identifier` selects the catalog path
  `data/custom/<type_name>/<identifier...>` and Redis/PostgreSQL filtering.
- JSON envelope (`to_json_bytes`): `type`, `data_type`, `payload`. Reconstruction
  (`from_json_bytes`, cache DB) needs the type registered.
- **Registration is required** for JSON reconstruction and Arrow/Parquet/Feather;
  an unregistered Python payload still routes in-process.
- Registration is process-wide and first-wins for Arrow handlers; after fixing
  a registered class's schema, restart the process.
- Catalog writes need `ts_init` in the Arrow schema, `timestamp("ns", tz="UTC")`
  for `ts_event`/`ts_init`, and ascending `ts_init`
  ([catalog write flow](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/custom_data.md#L258-L307)).
- `BacktestDataConfig` does not accept arbitrary custom types; add queried
  `CustomData` to a `BacktestEngine` with `add_data` (sorted by `ts_init` by default).
- `publish_data(data_type, data)` derives the topic from its `data_type`
  argument, which can differ from the wrapper's; `on_data` receives every
  subscribed custom type, so filter on `data.data_type`.
- `subscribe_data` without `client_id` installs only the local bus
  subscription; with `client_id` it also requests the data client.

## Python API surface (introspected on the wheel)

| Callable | Signature / note |
| --- | --- |
| `CustomData` | `(data_type, data)`; props `data`, `data_type`, `ts_event`, `ts_init`; `to_json_bytes()`, `CustomData.from_json_bytes(bytes)` |
| `DataType` | `(type_name, metadata=None, identifier=None)`; props `type_name`, `metadata`, `identifier`, `topic`; `DataType.from_str` |
| `register_custom_data_class` | `(data_class)` |
| `custom_data_backend_kind` | `(custom)` → e.g. `"python"` |
| `deserialize_custom_from_json` | `(type_name, payload)` |
| `customdataclass` | decorator in `nautilus_trader.model.custom` |
| `DataActor.subscribe_data` / `unsubscribe_data` | `($self, data_type, client_id=None, params=None)` |
| `DataActor.publish_data` | `($self, data_type, data)` |
| `DataActor.request_data` | `($self, data_type, client_id, start=None, end=None, limit=None, params=None, callback=None)` |
| `Cache.custom_data` / `custom_data_history` | `($self, data_type)` |
| `Cache.custom_data_at_index` | `($self, data_type, index)` |
| `ParquetDataCatalog.write_custom_data` | `($self, data, start=None, end=None, skip_disjoint_check=False)` |
| `ParquetDataCatalog.query_custom_data` | `($self, data_type, identifiers=None, start=None, end=None, where_clause=None)` |
| `NautilusDataType.Custom` | `(type_name)` |

## Example: route custom data through a BacktestEngine

Executed on the 2.0.0rc11 wheel (no registration, so no `pyarrow` needed).

```python
from nautilus_trader.backtest import BacktestEngine, BacktestEngineConfig
from nautilus_trader.common import DataActor
from nautilus_trader.model import CustomData, DataType
from nautilus_trader.model.custom import customdataclass


@customdataclass()
class NewsScore:  # ts_event/ts_init are constructor args, not fields
    symbol: str = ""
    score: float = 0.0


data_type = DataType("NewsScore", metadata={"source": "demo"})


class Receiver(DataActor):
    def on_start(self) -> None:
        self.received = []
        self.subscribe_data(data_type)  # local bus subscription only (no client_id)

    def on_data(self, data: CustomData) -> None:
        if data.data_type == data_type:  # on_data receives every subscribed custom type
            self.received.append((data.ts_init, data.data.symbol, data.data.score))


items = [CustomData(data_type, NewsScore(ts_event=t, ts_init=t, symbol="AAPL", score=s))
         for t, s in ((2, 0.5), (1, -0.25))]
engine = BacktestEngine(BacktestEngineConfig(bypass_logging=True, run_analysis=False))
actor = Receiver()
engine.add_actor(actor)
engine.add_data(items)  # unregistered in-process payload; sorted by ts_init by default
engine.run()
print(actor.received)
print(engine.cache.custom_data(data_type).data.score)  # latest cached value
try:
    CustomData.from_json_bytes(items[0].to_json_bytes())
except ValueError as e:
    print("ValueError:", e)  # JSON reconstruction needs registration
engine.dispose()
```

Observed: `[(1, 'AAPL', -0.25), (2, 'AAPL', 0.5)]`, `0.5`,
`ValueError: Unknown Data type: NewsScore`. Delivery during `run()` is queued;
see [callback delivery](actors.md#callback-delivery-during-a-run).

## Example: registered JSON-only class

Executed on the 2.0.0rc11 wheel. A hand-written class without an Arrow schema
registers for JSON and message-bus use, but registration still requires a
`decode_record_batch_py` class method.

```python
import json

from nautilus_trader.model import CustomData, DataType, custom_data_backend_kind, register_custom_data_class


class NewsScore:  # hand-written: JSON + message bus only, no Arrow schema
    def __init__(self, symbol: str, score: float, ts_event: int, ts_init: int) -> None:
        self.symbol, self.score, self.ts_event, self.ts_init = symbol, score, ts_event, ts_init

    @classmethod
    def type_name_static(cls) -> str:
        return "NewsScore"

    def to_json(self) -> str:
        return json.dumps(self.__dict__)

    @classmethod
    def from_json(cls, data):
        return cls(**(json.loads(data) if isinstance(data, (str, bytes)) else data))

    @classmethod
    def decode_record_batch_py(cls, metadata, batch):  # required by registration
        raise NotImplementedError("no Arrow support")

    def __eq__(self, other) -> bool:
        return isinstance(other, NewsScore) and self.__dict__ == other.__dict__


register_custom_data_class(NewsScore)
data_type = DataType("NewsScore", metadata={"source": "demo"}, identifier="AAPL")
item = CustomData(data_type, NewsScore("AAPL", 0.5, 1, 1))
restored = CustomData.from_json_bytes(item.to_json_bytes())
print(custom_data_backend_kind(item), restored.data.score, restored.data_type.identifier, restored == item)
print(data_type == DataType("NewsScore", metadata={"source": "demo"}), data_type.topic)
```

Observed: `python 0.5 AAPL True`, then
`False NewsScore.source=demo.identifier=AAPL`. Without the
`decode_record_batch_py` method, registration raised `TypeError: Custom data
class must have decode_record_batch_py(metadata, batch) class method`.

The pinned [catalog example](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/data/index.md#L703-L742)
(`@customdataclass` + `register_custom_data_class` + `write_custom_data`) was
**not executed**: see the `pyarrow` discrepancy below.

## Doc vs wheel / source

- **Identifier and equality.** The page says `identifier` does not affect
  routing, equality, or hashing. On the wheel and in the pinned source, the
  topic includes `.identifier=<id>`, and `DataType` equality/hash use the
  topic: same name and metadata with different identifiers compared unequal
  and had different hashes. Routing (executed in a `BacktestEngine`): a
  subscriber **without** identifier received data published with and without
  identifiers; a subscriber **with** identifier `A` received only `A`. The
  `if data.data_type == data_type` filter above therefore drops other identifiers.
- **`pyarrow` for `@customdataclass` registration.** Registering a
  `@customdataclass` class called `arrow_schema_py()`, which imports `pyarrow`;
  without it, `register_custom_data_class` raised `ModuleNotFoundError`. The
  wheel declares no `pyarrow` requirement, not even in an extra (only
  `visualization` extras). Unregistered use worked without it.
- **`to_json_bytes` type.** The stub declares `list[int]`; the wheel returned
  `bytes` (same pattern as the [cache discrepancy](cache.md#discrepancy-bytes-vs-integer-sequence)).

## Questions for the navigator

- Is the data only routed in-process, or must it be persisted, cached in
  Redis/PostgreSQL, or replayed from a catalog? That decides registration and
  whether `pyarrow` becomes a project dependency.
- What are `type_name`, metadata keys, and identifiers, and should a
  subscriber see all identifiers or one?
- Where do `ts_event` and `ts_init` come from, and what ordering applies?
- Does the payload come from a data client (`client_id`) or another component?

## Pitfalls

- Expecting `from_json_bytes` or catalog writes to work for an unregistered type.
- Assuming `identifier` does not change `DataType` equality (it does on rc11).
- Using `CustomData` as a dict key or set member (unhashable).
- Registering after the first use, or changing a schema without restarting.
- Integer `ts_*` Arrow fields or non-ascending `ts_init` in catalog writes.
- Copying a Rust macro path into a Python story; it is Rust-only.

## Checklist

- [ ] Persistence scope and `pyarrow` dependency decided by the navigator.
- [ ] `DataType` (name, metadata, identifier) agreed; equality impact checked.
- [ ] Registration happens once at startup, before construction/reconstruction.
- [ ] `on_data` filters on `data_type`; subscription scope (identifier) intended.
- [ ] Timestamps and ordering defined; catalog schema rules met if persisting.
