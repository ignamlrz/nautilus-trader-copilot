# Python: runtime model and public API

Source:
[python.md](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/python.md)
and the generated stubs under
[`python/nautilus_trader/`](https://github.com/nautechsystems/nautilus_trader/tree/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader)
(for example [`common/__init__.pyi`](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/common/__init__.pyi)).
For a mutable overview, see the current
[Python documentation](https://nautilustrader.io/docs/latest/concepts/python/);
the pinned revision above remains authoritative for this reference.
Evidence level: **source read**, with signatures **introspected on the `2.0.0rc11` wheel**
and the two examples below **executed**; no upstream test was run
([provenance](../provenance.md), [validation](../validation.md)).

## What it is / when it matters

Python is the composition and configuration layer over a Rust core (PyO3). Use this
page to decide where code runs, which classes you subclass, and which lifecycle calls
are safe. It is not a tutorial; the [backtesting](backtesting/index.md) and
[live](live.md) pages cover node setup in depth.

## Runtime model

| Layer | Responsibility |
| --- | --- |
| Python application | Configuration, composition, user components, analysis. |
| PyO3 bindings | Type conversion, argument validation, exceptions, ownership-safe wrappers. |
| Rust core | Domain types, engines, nodes, cache, portfolio, message bus, adapters. |

Python objects such as `Cache` and `Portfolio` are wrappers over Rust-owned state. Nodes
expose bounded inspection and control methods rather than their internal engines.

## User components

| Component | Wheel location (verified) | Use |
| --- | --- | --- |
| `DataActor` | `nautilus_trader.common` | Subscribe to data, handle events, non-trading workflows. |
| `Strategy` | `nautilus_trader.trading` | Trading decisions and order submission. |
| `ExecutionAlgorithm` | `nautilus_trader.trading` | Split or schedule routed orders. |
| `Controller` | `nautilus_trader.trading` | Create and manage actors and strategies from `ImportableControllerConfig`. |

Callbacks run **synchronously** on the event-processing thread. Blocking I/O or long
computations delay market data and order handling; offload them.

Handler names matter. On the wheel the quote handler is `on_quote`; `on_quote_tick` does not
exist on `DataActor`, and a method with that name is silently never called. Check the stub
(`DataActor` defines `on_quote`, `on_bar`, `on_data`, and others) before writing a handler.

## Public API surface (introspected on the wheel)

| Class | Member | Signature |
| --- | --- | --- |
| `DataActor` | `subscribe_quotes` | `(instrument_id, client_id=None, params=None)` |
| `DataActor` | `subscribe_trades` | `(instrument_id, client_id=None, params=None)` |
| `DataActor` | `subscribe_bars` | `(bar_type, client_id=None, params=None)` |
| `DataActor` | `request_bars` | `(bar_type, start=None, end=None, limit=None, client_id=None, params=None, callback=None)` |
| `Strategy` | `submit_order` | `(order, position_id=None, client_id=None, params=None)` |
| `Strategy` | `modify_order` | `(client_order_id, quantity=None, price=None, trigger_price=None, client_id=None, params=None)` |
| `Strategy` | `cancel_order` | `(client_order_id, client_id=None, params=None)` |
| `Strategy` | `close_position` | `(position, client_id=None, tags=None, time_in_force=None, reduce_only=None, quote_quantity=None, params=None)` |
| `ExecutionAlgorithm` | `spawn_market` | `(primary, quantity, time_in_force=..., reduce_only=False, tags=None, reduce_primary=True)` |
| `ExecutionAlgorithm` | `spawn_limit` | `(primary, quantity, price, time_in_force=..., expire_time=None, post_only=False, reduce_only=False, display_qty=None, emulation_trigger=None, tags=None, reduce_primary=True)` |
| `Controller` | `create_strategy_from_config` | `(strategy_config, start=True)` |
| `Controller` | `start_strategy` / `stop_strategy` | `(strategy_id)` |
| `LiveNode` | `build` (static) | `(name, config=None, *, data_factories=None, exec_factories=None)` |
| `LiveNode` | `run` / `run_async` / `handle` / `dispose` | `()` |
| `LiveNodeHandle` | `stop` | `()` |
| `BacktestEngine` | `add_venue` | `(venue, oms_type, account_type, starting_balances, ..., fee_model=None, ...)` |
| `BacktestEngine` | `run` | `(start=None, end=None, run_config_id=None, streaming=False)` |
| `BacktestEngine` | `get_result` / `dispose` | `()` |
| `BacktestNode` | `build` / `run` / `dispose` | `()` |
| `BacktestNode` | `add_builtin_strategy` | `(run_config_id, type_name, config)` |
| `BacktestNode` | `get_engine_cache` / `get_engine_portfolio` | `(run_config_id)` |
| `ImportableControllerConfig` | constructor | `(controller_path, config_path, config)` |

`LiveNode` cannot be constructed directly (`TypeError: cannot create ... instances`). Use
`LiveNode.build(name, config)` or `LiveNodeBuilder`.

## Examples

Executed on the 2.0.0rc11 wheel: a `DataActor` over an inline backtest, and an offline
`LiveNode` build and dispose (no venue connection, no credentials).

```python
from nautilus_trader.backtest import BacktestEngine
from nautilus_trader.common import DataActor
from nautilus_trader.config import BacktestEngineConfig
from nautilus_trader.execution import FixedFeeModel
from nautilus_trader.live import LiveNode, LiveNodeConfig
from nautilus_trader.model import AccountType, Currency, Money, OmsType, Price, Quantity, QuoteTick, TraderId, Venue
from nautilus_trader.testkit.providers import TestInstrumentProvider


class QuoteCounter(DataActor):
    def __init__(self):
        super().__init__()
        self.count = 0

    def on_start(self):
        self.subscribe_quotes(self.instrument_id)

    def on_quote(self, tick):
        self.count += 1


usd = Currency.from_str("USD")
inst = TestInstrumentProvider.audusd_sim()
engine = BacktestEngine(BacktestEngineConfig(trader_id=TraderId("TESTER-001")))
engine.add_venue(
    venue=Venue("SIM"),
    oms_type=OmsType.NETTING,
    account_type=AccountType.MARGIN,
    base_currency=usd,
    starting_balances=[Money(1_000_000, usd)],
    fee_model=FixedFeeModel(Money(0, usd)),
)
engine.add_instrument(inst)
ticks = [
    QuoteTick(inst.id, Price.from_str("0.80000"), Price.from_str("0.80010"),
              Quantity.from_str("1000"), Quantity.from_str("1000"), ts, ts)
    for ts in range(1_000, 6_000, 1_000)
]
engine.add_data(ticks)
actor = QuoteCounter()
actor.instrument_id = inst.id
engine.add_actor(actor)
engine.run()
print("quotes seen:", actor.count)
engine.dispose()

node = LiveNode.build("live-demo", LiveNodeConfig(trader_id=TraderId("LIVE-001")))
handle = node.handle()
print("running:", node.is_running, "| state:", handle.state)
node.dispose()
print("disposed")
```

Observed output (log lines omitted):

```text
quotes seen: 5
running: False | state: NodeState.IDLE
disposed
```

Not executed: `LiveNode.run_async()` hosting and `LiveNodeHandle.stop()` with a running
node. These need a host event loop and a long-running lifecycle, and were not run here.
The hosted-loop rules above come from the source page.

## Ownership and lifecycle

- `BacktestNode` keeps its engines internal. Preserve one for inspection with
  `dispose_on_completion=False` on `BacktestRunConfig`, then use `get_engine_cache` and
  `get_engine_portfolio`.
- `LiveNode.run_async()` lends the node to its coroutine. Node state access raises during the
  run, while `is_running` and `handle()` remain available. A `dispose()` during the run is a
  no-op; call it again after the run finishes.
- Concurrent `LiveNode` or `BacktestNode` instances in one process are not supported. Dispose
  one node before building the next.

## Doc-vs-wheel discrepancies

- The source says the `BacktestNode` exposes "cache, portfolio, statistics, and report methods".
  On the wheel `BacktestNode` has `get_engine_cache`, `get_engine_portfolio`, and `generate_*_report`
  methods, but **no** `cache`, `portfolio`, or `statistics` attribute.
- The Rust capability matrix marks DataEngine, ExecutionEngine, RiskEngine, and OrderEmulator as
  present in Python. On the wheel only their config classes are exported
  (`DataEngineConfig`, `RiskEngineConfig`, `ExecutionEngineConfig`, `OrderEmulatorConfig`).
  See [Rust](rust.md#capability-matrix).

## Pitfalls

- Blocking calls inside callbacks stall the engine. Keep handlers short.
- Constructing `LiveNode` directly instead of `LiveNode.build` raises `TypeError`.
- Holding a reference to a disposed node and reusing it. Create a new node instead.
- Assuming a Rust-bound attribute absent from the stubs is supported. Check the stub first.

## Questions for the navigator before choosing

- Which component owns the decision: a strategy, an actor, or an execution algorithm?
- Backtest, sandbox, or live first? The lifecycle and inspection rules differ.
- Will the process host an existing asyncio or ASGI application? If yes, read the hosted-loop
  rules in [live](live.md) before choosing `run_async()`.

## Checklist

- [ ] Handler names match the wheel stub (`on_quote`, not `on_quote_tick`).
- [ ] Nodes created with `LiveNode.build` or `LiveNodeBuilder`.
- [ ] Callbacks return promptly; no blocking I/O.
- [ ] Inspection of a finished backtest uses `dispose_on_completion=False`.
- [ ] Node disposed before a replacement node is built.
