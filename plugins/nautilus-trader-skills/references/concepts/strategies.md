# Strategies: configuration, orders, and handlers

Source: [strategies.md](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/strategies.md),
[trading stubs](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/trading/__init__.pyi#L519-L1114),
[`OrderFactory` stub](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/common/__init__.pyi#L1391-L1630),
[execution OMS](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/execution/index.md#L93-L139).
Mutable overview: [Strategies](https://nautilustrader.io/docs/latest/concepts/strategies/); the pinned revision governs this page.
Evidence: **source read**; signatures **introspected on the `2.0.0rc11` wheel**; examples **executed on that wheel** with a test instrument. No upstream test run ([provenance](../provenance.md), [validation](../validation.md)).
Data subscriptions, timers and lifecycle are inherited from [actors](actors.md); delivery timing is in [callback queueing](callback_queueing.md).

## What it is

`Strategy` (`from nautilus_trader.trading import Strategy`) is a `DataActor` plus
order management. Use it only when the approved story manages orders.
`clock`, `cache`, `portfolio`, and `order_factory` raise `RuntimeError` until
registration. The registered identity is `self.strategy_id`; there is no `self.id`.


## `StrategyConfig` (introspected)

`StrategyConfig(strategy_id=None, order_id_tag=None, oms_type=None, external_order_instrument_ids=None, manage_contingent_orders=False, manage_gtd_expiry=False, manage_stop=False, market_exit_interval_ms=100, market_exit_max_attempts=100, market_exit_time_in_force=GTC, market_exit_reduce_only=True, use_uuid_client_order_ids=False, use_hyphens_in_client_order_ids=True, log_events=True, log_commands=True, log_rejected_due_post_only_as_warning=True, **_kwargs)`

| Field | Meaning (upstream detail) |
| --- | --- |
| `strategy_id`, `order_id_tag` | Identity; tag rules at [L996-L1039](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/strategies.md#L996-L1039) |
| `oms_type` | Unset uses the execution client's OMS; `NETTING`/`HEDGING` override it |
| `manage_stop`, `market_exit_*` ([L716-L792](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/strategies.md#L716-L792)); `manage_gtd_expiry` ([L969-L994](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/strategies.md#L969-L994)); `external_order_instrument_ids` ([L909-L967](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/strategies.md#L909-L967)) | Exit, GTD expiry, and live external-order claims |
| `manage_contingent_orders`, `use_*_client_order_ids`, `log_*` | On the wheel and stub; not described here |

Base fields are validated by the Rust `__new__` (see the config example).

## Strategy commands and order factory (introspected)

`submit_order(order, position_id=None, client_id=None, params=None)`,
`submit_order_list`, `modify_order(client_order_id, quantity=None, price=None,
trigger_price=None, ...)`, `modify_orders`, `cancel_order`, `cancel_orders`,
`cancel_all_orders(instrument_id, order_side=None, ..., strategy_only=True)`,
`close_position`, `close_all_positions`, `market_exit()`, `is_exiting()`,
`post_market_exit()`, `query_order`, `query_account`. `order_factory`
(`nautilus_trader.common.OrderFactory`) builds `market`, `limit`, `stop_market`,
`stop_limit`, `market_to_limit`, `market_if_touched`, `limit_if_touched`,
`trailing_stop_market`, `trailing_stop_limit`, `bracket` orders.

Routing ([L546-L714](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/strategies.md#L546-L714)):
`emulation_trigger` goes to `OrderEmulator`, else `exec_algorithm_id` goes to the
`ExecutionAlgorithm`, else `RiskEngine`. `cancel_all_orders(..., strategy_only=False)`
can cancel other strategies' orders: a navigator decision, not a default.

## Handlers

Order events call the specific handler, then `on_order_event`; position events
call the specific handler, then `on_position_event`. Python has no generic
`on_event`. The wheel also exposes `on_market_exit`, `on_data_response`,
`on_queue_state`, and `on_socket_state`, which the page's handler list omits.
Order/position/data handlers run only while `RUNNING`.

## Backtest harness used by the examples

Executed on the 2.0.0rc11 wheel. Fees, balances, sizes and prices are fixtures, not recommendations.
`TestInstrumentProvider` is imported from `nautilus_trader.testkit.providers`.

```python
# harness.py
from decimal import Decimal
from nautilus_trader.backtest import BacktestEngine, BacktestEngineConfig
from nautilus_trader.execution import MakerTakerFeeModel
from nautilus_trader.model import AccountType, Currency, Money, OmsType, Price, Quantity, QuoteTick, Venue
from nautilus_trader.testkit.providers import TestInstrumentProvider

INSTRUMENT = TestInstrumentProvider.audusd_sim()

def make_engine(n_quotes=2, step_ns=1, size=1_000_000, oms_type=OmsType.NETTING):
    usd = Currency.from_str("USD")
    engine = BacktestEngine(BacktestEngineConfig(bypass_logging=True, run_analysis=False))
    engine.add_venue(venue=Venue("SIM"), oms_type=oms_type, account_type=AccountType.MARGIN,
                     starting_balances=[Money(1_000_000, usd)], base_currency=usd,
                     fee_model=MakerTakerFeeModel(maker_rate=Decimal(0), taker_rate=Decimal(0)))
    engine.add_instrument(INSTRUMENT)
    engine.add_data([QuoteTick(INSTRUMENT.id, Price.from_str("0.90000"), Price.from_str("0.90002"),
                               Quantity.from_int(size), Quantity.from_int(size), ts, ts)
                     for ts in range(1, n_quotes * step_ns + 1, step_ns)])
    return engine
```


## Example: market order on a quote

Executed on the 2.0.0rc11 wheel.

```python
from harness import INSTRUMENT, make_engine
from nautilus_trader.config import StrategyConfig
from nautilus_trader.model import OrderSide, Quantity, StrategyId
from nautilus_trader.trading import Strategy

class OneShot(Strategy):
    def on_start(self):
        self.subscribe_quotes(INSTRUMENT.id)
    def on_quote(self, quote):
        if self.cache.orders(strategy_id=self.strategy_id):
            return
        order = self.order_factory.market(INSTRUMENT.id, OrderSide.BUY, Quantity.from_int(100_000))
        self.submit_order(order)
        print("submitted", order.client_order_id, self.cache.order(order.client_order_id).status)
    def on_order_filled(self, event):
        print("filled", event.last_qty, event.last_px, "open positions:", len(self.cache.positions_open()))
    def on_position_opened(self, event):
        print("position", event.position_id, event.side, event.quantity)

engine = make_engine(n_quotes=2)
engine.add_strategy(OneShot(StrategyConfig(strategy_id=StrategyId("OneShot-001"))))
engine.run()
print("orders:", engine.get_result().total_orders)
engine.dispose()
```

Output: `submitted O-19700101-000000-001-001-1 INITIALIZED`, `filled 100000
0.90002 open positions: 1`, `position AUD/USD.SIM-OneShot-001 LONG 100000`,
`orders: 1`. With default `use_market_order_acks=False` the simulated venue
sends no `OrderAccepted` for market orders.

## Example: modify, then cancel a resting limit

Executed on the 2.0.0rc11 wheel.

```python
from harness import INSTRUMENT, make_engine
from nautilus_trader.config import StrategyConfig
from nautilus_trader.model import OrderSide, Price, Quantity
from nautilus_trader.trading import Strategy

class Resting(Strategy):
    def on_start(self):
        self.subscribe_quotes(INSTRUMENT.id)
        order = self.order_factory.limit(INSTRUMENT.id, OrderSide.BUY,
                                         Quantity.from_int(100_000), Price.from_str("0.89000"))
        self.submit_order(order)
    def on_order_accepted(self, event):
        try:
            self.modify_order(event.client_order_id)  # nothing to change
        except RuntimeError as e:
            print("modify without changes:", e)
        self.modify_order(event.client_order_id, quantity=Quantity.from_int(50_000))
    def on_order_updated(self, event):
        print("updated qty:", event.quantity)
        self.cancel_order(event.client_order_id)
    def on_order_event(self, event):
        print(type(event).__name__, self.cache.order(event.client_order_id).status)

engine = make_engine(n_quotes=3)
engine.add_strategy(Resting(StrategyConfig()))
engine.run()
engine.dispose()
```

Output (abridged): `OrderSubmitted SUBMITTED`; `RuntimeError` (no changed values);
`OrderAccepted PENDING_UPDATE` (cache already ahead); `updated qty: 50000`;
`OrderUpdated PENDING_CANCEL`; `OrderCanceled CANCELED`. No `OrderInitialized`
is delivered for an order submitted in `on_start`; see
[callback queueing](callback_queueing.md).

## Example: market exit

Executed on the 2.0.0rc11 wheel. Quotes 1 s apart so the default
`market_exit_interval_ms` checks can run inside the data range.

```python
from harness import INSTRUMENT, make_engine
from nautilus_trader.config import StrategyConfig
from nautilus_trader.model import OrderSide, Quantity
from nautilus_trader.trading import Strategy

class Exiter(Strategy):
    def on_start(self):
        self.subscribe_quotes(INSTRUMENT.id)
        self.quotes = 0
    def on_quote(self, quote):
        self.quotes += 1
        if self.quotes == 1:
            self.submit_order(self.order_factory.market(INSTRUMENT.id, OrderSide.BUY, Quantity.from_int(100_000)))
        elif self.quotes == 2:
            self.market_exit()
            print("is_exiting:", self.is_exiting())
            self.submit_order(self.order_factory.market(INSTRUMENT.id, OrderSide.BUY, Quantity.from_int(100_000)))
    def on_order_denied(self, event):
        print("denied:", event.reason)
    def on_order_filled(self, event):
        print("filled", event.order_side.name, event.last_qty, self.cache.order(event.client_order_id).tags)
    def on_market_exit(self):
        print("on_market_exit")
    def post_market_exit(self):
        print("post_market_exit, open positions:", len(self.cache.positions_open()), "running:", self.is_running())

engine = make_engine(n_quotes=4, step_ns=1_000_000_000)
engine.add_strategy(Exiter(StrategyConfig()))
engine.run()
engine.dispose()
```

Output: `filled BUY 100000 None`, `on_market_exit`, `is_exiting: True`,
`denied: MARKET_EXIT_IN_PROGRESS`, `filled SELL 100000 ['MARKET_EXIT']`,
`post_market_exit, open positions: 0 running: True`. Separately, with
`StrategyConfig(manage_stop=True)` and a position open at end of data, the
strategy called `on_market_exit` but not `on_stop` and was still running after
`engine.run()` ([L777-L783](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/strategies.md#L777-L783)).

## Example: OMS and position IDs

Executed on the 2.0.0rc11 wheel; `TwoBuys` submits a 100,000 market BUY on each
of two quotes, with `make_engine(n_quotes=2, oms_type=venue_oms)` and
`StrategyConfig(oms_type=strategy_oms)`. Observed `engine.cache.positions()` IDs:

| Venue OMS | Strategy `oms_type` | Position IDs |
| --- | --- | --- |
| `NETTING` | `None` | `AUD/USD.SIM-TwoBuys-000` (one) |
| `HEDGING` | `None` | `P-19700101-000000-001-000-1`, `...-2` |
| `NETTING` | `HEDGING` | `P-...-1`, `P-...-2` (virtual positions) |

## Example: config subclass and identity

Executed on the 2.0.0rc11 wheel. Pattern: `__new__` and `__init__` take keyword-only own fields plus `**_kwargs`; `__new__` forwards base kwargs; `__init__` calls `super().__init__()` with no arguments.

```python
from nautilus_trader.config import StrategyConfig
from nautilus_trader.model import StrategyId

class MyConfig(StrategyConfig):
    def __new__(cls, *, instrument_id="AUD/USD.SIM", trade_size=1, **_kwargs):
        return super().__new__(cls, **_kwargs)
    def __init__(self, *, instrument_id="AUD/USD.SIM", trade_size=1, **_kwargs):
        super().__init__()
        self.instrument_id, self.trade_size = instrument_id, trade_size

cfg = MyConfig(strategy_id=StrategyId("MyStrategy-001"), manage_stop=True, trade_size=5)
print(cfg.strategy_id, cfg.manage_stop, cfg.instrument_id, cfg.trade_size)
```

Output: `MyStrategy-001 True AUD/USD.SIM 5`. Registered IDs: `strategy_id="MyStrategy-PRIMARY", order_id_tag="ABC"` gives `MyStrategy-PRIMARY-ABC`; `order_id_tag="XYZ"` gives `MyStrategy-XYZ`; neither gives `MyStrategy-000` in a fresh engine. `order_id_tag="A-B"` raises `ValueError`; `manage_stop="yes"` raises `TypeError`; re-adding `MyStrategy-001` raises `RuntimeError: Strategy MyStrategy-001 is already registered`.

## Questions for the navigator

- Strategy or actor? Which component owns orders per instrument?
- Order types, sides, sizes, prices, TIF, emulation or exec algorithm? (Never default them.)
- Strategy OMS vs venue OMS; are virtual positions intended?
- Stop semantics (`stop()`, `manage_stop`, `market_exit()`, `close_all_positions`) and `market_exit_*` values?
- Is `cancel_all_orders(strategy_only=False)` cross-strategy scope intended? GTD: venue-managed or `manage_gtd_expiry`?


## Pitfalls

- Handler exceptions are **logged, not raised**; `engine.run()` completes. With `bypass_logging=True` they are invisible. Assert on outcomes.
- Expect no `on_order_initialized` for orders submitted in `on_start`, and no `OrderAccepted` for simulated market orders by default.
- `modify_order` with no changed values raises `RuntimeError`; a managed stop at end of backtest does not complete `on_stop`.
- Hyphens in `order_id_tag` and duplicate `strategy_id`s are rejected.

## Checklist

- [ ] Ownership, order types, parameters, OMS, and stop/exit behavior approved by the navigator.
- [ ] Unique `strategy_id`/tag per instance; no `-` in tags.
- [ ] Tests assert delivered events and cache outcomes.
