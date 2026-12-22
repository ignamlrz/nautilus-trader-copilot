# Callback queueing: what a handler can assume

Source:
[callback_queueing.md](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/callback_queueing.md)
(new in rc11) and the
[trading stubs](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/trading/__init__.pyi#L519-L1060).
For a mutable overview, see the current
[Callback Queueing documentation](https://nautilustrader.io/docs/latest/concepts/callback_queueing/);
the pinned revision remains authoritative for this reference.
Evidence level: **source read**; three backtest scenarios were **executed on
the `2.0.0rc11` wheel** with the harness from [strategies](strategies.md#backtest-harness-used-by-the-examples);
live delivery, queue limits, and failure handling were **not checked**
([provenance](../provenance.md), [validation](../validation.md)).
This is the detailed home for the delivery rules summarized in
[actors](actors.md#callback-delivery-during-a-run) and [cache](cache.md#timing).

## What it is / when it matters

During a **run** (`BacktestEngine.run()`/`end()`; live `LiveNode.run()` or the
`run_async()` coroutine; sandbox follows live) the `on_*` callbacks of actors,
strategies, and execution algorithms are queued and delivered at boundary
points in publication order. Outside a run, delivery is synchronous. It matters
whenever a handler reads the cache, submits orders, publishes, or stops.

## Delivery rules ([L17-L45](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/callback_queueing.md#L17-L45))

| Rule | Guarantee |
| --- | --- |
| Boundary points | Backtest: after each data point, venue settling pass, timer handler; all pending delivered before time advances. Live: start of each loop turn (+ reconciliation passes), up to 1,024 slots per pass |
| Publication order | Across all components and topics |
| Component order | Higher subscription priority first; equal priority is **unspecified and can differ between runs** |
| Cause before effect | All pending callbacks for A run before callbacks for B published by A's handler |
| No nesting | A handler completes before the next starts |
| Running gate | Data/order/position handlers run only if the component was running at arrival and its lifecycle did not change before delivery |

Quote/trade/bar subscriptions take no priority, so two components on the same
data must not depend on each other's order. Chain dependent work through
`publish_signal` + `subscribe_signal(name, priority=...)` or custom data
([messaging](message_bus.md)).

## Calls made inside a handler ([L47-L61](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/callback_queueing.md#L47-L61))

| Call | Applied before it returns | Runs after the handler returns |
| --- | --- | --- |
| `submit_order` | Order in cache as `INITIALIZED` | `on_order_initialized`, `on_order_submitted` |
| `publish_signal`, `publish_data` | Queued per subscriber | Each subscriber's handler |
| `stop()` without `manage_stop` | Strategy stops; `on_stop` runs | Pending handlers for it are skipped |
| `stop()` with `manage_stop` | Market exit starts | `post_market_exit`, then `on_stop` |
| Other lifecycle calls, save/load | Whole effect | None |

## State a handler reads ([L63-L117](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/callback_queueing.md#L63-L117))

The cache is **never behind** the event (updates are applied before publishing)
and **possibly ahead** (all events of one operation are applied before the
boundary). There is no event-time snapshot, by design.

| Question | Read |
| --- | --- |
| What did this event do? | The event (`event.last_qty`), and `order.events()` up to `event.event_id` if needed |
| What should the strategy do now? | Cache and portfolio (`order.is_closed`, `portfolio.net_position(...)`) |

Running totals must add `event.last_qty`, not `order.filled_qty`. Price
restatements repeat a `trade_id` at a new price and add no quantity: the doc's
handler scans `order.events()` up to the current `event_id` and skips a
repeated `trade_id`; synthetic spread-leg fills may have no cached order, and
purged orders lose their history (see the doc snippet; not executed here).

## Example: `OrderAccepted` sees `FILLED`

Executed on the 2.0.0rc11 wheel. A marketable limit (at the ask) is accepted
and filled in one settling pass, so the cache is already `FILLED` when the
`OrderAccepted` event reaches `on_order_event`.

```python
from harness import INSTRUMENT, make_engine
from nautilus_trader.config import StrategyConfig
from nautilus_trader.model import OrderSide, Price, Quantity
from nautilus_trader.trading import Strategy

class Probe(Strategy):
    def on_start(self):
        self.subscribe_quotes(INSTRUMENT.id)
    def on_quote(self, quote):
        if self.cache.orders(strategy_id=self.strategy_id):
            return
        order = self.order_factory.limit(INSTRUMENT.id, OrderSide.BUY,  # marketable: at the ask
                                         Quantity.from_int(100_000), Price.from_str("0.90002"))
        self.submit_order(order)
        self.show("submit_order returned", order.client_order_id)
    def show(self, step, client_order_id):
        status = self.cache.order(client_order_id).status
        print(f"{step:<22} cache={status.name:<11} open_positions={len(self.cache.positions_open())}")
    def on_order_event(self, event):
        self.show(type(event).__name__, event.client_order_id)
    def on_position_opened(self, event):
        print(f"{'PositionOpened':<22} event.quantity={event.quantity}")

engine = make_engine(n_quotes=2)
engine.add_strategy(Probe(StrategyConfig()))
engine.run()
engine.dispose()
```

Output (matches the doc's first scenario):

```text
submit_order returned  cache=INITIALIZED open_positions=0
OrderInitialized       cache=INITIALIZED open_positions=0
OrderSubmitted         cache=SUBMITTED   open_positions=0
OrderAccepted          cache=FILLED      open_positions=1
OrderFilled            cache=FILLED      open_positions=1
PositionOpened         event.quantity=100000
```

## Example: several fills in one pass

Executed on the 2.0.0rc11 wheel: same structure, a market BUY of 5,000 with
`make_engine(n_quotes=1, size=2_000)` (top of book smaller than the order),
`on_order_filled` printing `event.last_qty` and `cache.order(...).filled_qty`,
`on_position_event` printing `event.quantity`. Output:

```text
on_order_filled last_qty 2000 cache filled_qty 5000
PositionOpened event.quantity 2000
on_order_filled last_qty 3000 cache filled_qty 5000
PositionChanged event.quantity 5000
```

Summing `filled_qty` per callback would count 10,000.

## Lifecycle gating: submitting from `on_start`

Executed on the 2.0.0rc11 wheel. In `on_start`, `is_running()` was `False`
(`ComponentState.STARTING`). A market order submitted there produced
`on_order_event` for `OrderSubmitted` and `OrderFilled` only; neither
`on_order_initialized` nor `on_order_event(OrderInitialized)` ran. This is
consistent with the running gate; the page does not state this case explicitly.

## Synchronous paths ([L241-L251](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/callback_queueing.md#L241-L251))

- Outside a run (before, after, between streaming batches).
- `subscribe_topic` callables run before `publish_message` returns, even during a run.
- A `callback` passed to `set_timer`/`set_time_alert` runs when the timer is
  handled (live: possibly before pending callbacks). Without a callback,
  `on_time_event` goes through the queue.

## Limits and failures ([L253-L302](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/callback_queueing.md#L253-L302))

Fixed, non-configurable safety limits per engine/node thread: 65,536 pending
callbacks, 128 MiB pending event storage, 1,048,576 callbacks caused by one
original event. Exceeding one is **fatal for the run**: no further callbacks,
no rollback, `run` raises `RuntimeError` (`Callback storage limit exceeded` /
`Callback chain delivery limit exceeded`), strategies stop **without market
exit** (`on_stop` runs; live discards commands sent from `on_stop` and can
leave venue exposure). Not executed here.

## Backtest vs live ([L304-L321](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/callback_queueing.md#L304-L321))

Same rules, different boundaries. A backtest shows the cache ahead when the
venue emits several events in one pass; live, when one operation applies
several events (venue report with fills, batch cancel) or callbacks wait in a
backlog. A live handler for the first example may read `ACCEPTED`. Never make
logic depend on reading an intermediate status (`ACCEPTED`,
`PARTIALLY_FILLED`) from the cache.

## Questions for the navigator

- Which decisions use event payloads vs current cache/portfolio state?
- Do any components depend on each other's handling order? Which signal/priority chain replaces that?
- Which orders may be submitted from `on_start`, given its callbacks are not delivered?
- How should a fatal callback failure in live be detected and venue exposure handled?

## Pitfalls

- Inferring what an event did from the cache, or accumulating `filled_qty`.
- Asserting intermediate cache statuses in tests; they differ between backtest and live.
- Relying on equal-priority component order (can change between identical runs).
- Expecting timer `callback`s or `subscribe_topic` handlers to be queued.
- Unbounded publish cycles between components (chain limit is fatal).

## Checklist

- [ ] Handlers use the event for "what happened", the cache for "what now".
- [ ] Running totals add per-event quantities and handle restatements.
- [ ] No dependency on component order or intermediate cache statuses.
- [ ] `on_start` submissions do not rely on `on_order_initialized`.
- [ ] Live failure/exposure procedure agreed before running a node.
