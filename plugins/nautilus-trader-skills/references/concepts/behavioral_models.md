# Behavioral models: fill, fee, margin, latency

Source:
[behavioral_models.md](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/behavioral_models.md),
the [execution stubs](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/execution/__init__.pyi)
(fill, fee, latency models) and the
[`MarginModel` stub](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/model/__init__.pyi#L3215-L3232).
For a mutable overview, see the current
[Behavioral Models documentation](https://nautilustrader.io/docs/latest/concepts/behavioral_models/);
the pinned revision remains authoritative for this reference.
Evidence level: **source read**; constructors below **introspected on the
`2.0.0rc11` wheel**; one custom fee + latency backtest was **executed on that
wheel**. Custom fill and margin models, sandbox, `BacktestNode` failure
handling and model state across `reset()` were **not checked**
([provenance](../provenance.md), [validation](../validation.md)).

## What it is / when it matters

A behavioral model is a pluggable rule the engine calls through a defined
interface: fill eligibility/slippage/liquidity, commission, margin, or
simulated command latency. It matters whenever backtest or sandbox results are
used to judge a strategy: the chosen models shape fills, costs and timing.
Fill and latency models **only affect simulation**; they say nothing about
when or whether a live venue fills. Changing a model does not change order-state
validation or routing. Which model and which parameters is a navigator
decision; the values in examples are fixtures.

## Families and Python surface (introspected)

| Family | Import | Built-ins (constructor) | Custom Python hook |
| --- | --- | --- | --- |
| Fill | `nautilus_trader.execution` | `DefaultFillModel`, `BestPriceFillModel`, `TwoTierFillModel` `(prob_fill_on_limit=1.0, prob_slippage=0.0, random_seed=None)`; also `ThreeTierFillModel`, `ProbabilisticFillModel`, `SizeAwareFillModel`, `LimitOrderPartialFillModel`, `CompetitionAwareFillModel`, `VolumeSensitiveFillModel`, `MarketHoursFillModel`, `OneTickSlippageFillModel` | `FillModel` subclass: `is_limit_filled()`, `is_slipped()`, `fill_limit_inside_spread()`, `get_orderbook_for_fill_simulation(instrument, order, best_bid, best_ask)` |
| Fee | `nautilus_trader.execution` | `MakerTakerFeeModel(maker_rate, taker_rate, overrides=None)`, `FixedFeeModel(commission, charge_commission_once=None, change_commission_once=None)`, `PerContractFeeModel(commission)`, `ProbabilityPriceFeeModel(maker_rate, taker_rate, overrides=None)`, `CappedOptionFeeModel(maker_rate, taker_rate, cap_rate=None, overrides=None)`, `TieredNotionalOptionFeeModel(maker_rate, taker_rate, overrides=None)` | `FeeModel` subclass or object with `get_commission(order, fill_quantity, fill_px, instrument) -> Money`; optional `get_commission_with_context(..., underlying_px=None)` |
| Margin | `nautilus_trader.model` | `StandardMarginModel()`, `LeveragedMarginModel()` | `MarginModel` subclass: `calculate_initial_margin` / `calculate_maintenance_margin(instrument, quantity, price, leverage, use_quote_for_inverse=None)`; contract in [accounting](accounting.md) |
| Latency | `nautilus_trader.execution` | `StaticLatencyModel(base_latency_nanos=0, insert_latency_nanos=0, update_latency_nanos=0, cancel_latency_nanos=0)` | `LatencyModel` subclass overriding **all** of `get_insert_latency`, `get_update_latency`, `get_delete_latency(command, ts_now) -> int` ns |

Models are passed as objects (keyword arguments recommended) to
`BacktestVenueConfig(..., fill_model, fee_model, margin_model, latency_model, modules)`,
`BacktestEngine.add_venue(...)` (same keywords plus `use_message_queue=True`),
`BacktestEngine.change_fill_model(venue, fill_model)`, and
`nautilus_trader.adapters.sandbox.SandboxExecutionClientConfig(...)` (all four
model keywords). Full fill-model list and book-type effects: pinned
[fill-models.md](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/backtesting/fill-models.md);
margin selection: [accounting](accounting.md) and
[backtesting](backtesting/index.md).

## Latency model contract ([L89-L146](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/behavioral_models.md#L89-L146))

| Method | Commands (import from `nautilus_trader.live`) |
| --- | --- |
| `get_insert_latency` | `SubmitOrder`, `SubmitOrderList` |
| `get_update_latency` | `ModifyOrder`, `BatchModifyOrders` |
| `get_delete_latency` | `CancelOrder`, `BatchCancelOrders`, `CancelAllOrders` |

- Return an `int` in `[0, 2**64 - 1]` ns including any base latency; booleans are invalid. Called once per command (batches get one delay).
- Backtest arrival = `command.ts_init + delay`, processed at the first eligible settlement point; sandbox arrival = receipt `ts_now + delay`.
- Called only for queued commands: `BacktestVenueConfig` venues always queue; `add_venue(use_message_queue=False)` bypasses the model.
- Errors/invalid delays: `BacktestEngine.run()`/`end()` raises `RuntimeError` (call `engine.reset()` before rerunning); `BacktestNode` logs and omits the result unless `raise_exception=True`; sandbox rejects/denies the command and discards a failed `CancelAllOrders`.

## Example: custom fee and latency models

Executed on the 2.0.0rc11 wheel, using the harness from
[strategies](strategies.md#backtest-harness-used-by-the-examples) (quotes 1 ms
apart). Values are illustrative.

```python
from harness import INSTRUMENT, make_engine
from nautilus_trader.config import StrategyConfig
from nautilus_trader.execution import FeeModel, LatencyModel
from nautilus_trader.model import Money, OrderSide, Quantity
from nautilus_trader.trading import Strategy

class FlatFee(FeeModel):
    def get_commission(self, order, fill_quantity, fill_px, instrument):
        return Money(1.25, instrument.quote_currency)

class FixedDelay(LatencyModel):
    def __init__(self):
        self.calls = []
    def get_insert_latency(self, command, ts_now):
        self.calls.append((type(command).__name__, ts_now))
        return 1_000_000
    def get_update_latency(self, command, ts_now):
        return 0
    def get_delete_latency(self, command, ts_now):
        return 0

class Buyer(Strategy):
    def on_start(self):
        self.subscribe_quotes(INSTRUMENT.id)
    def on_quote(self, quote):
        if not self.cache.orders(strategy_id=self.strategy_id):
            self.submit_order(self.order_factory.market(INSTRUMENT.id, OrderSide.BUY, Quantity.from_int(100_000)))
    def on_order_filled(self, event):
        print("fill ts_event:", event.ts_event, "commission:", event.commission)

latency = FixedDelay()
engine = make_engine(n_quotes=3, step_ns=1_000_000, fee_model=FlatFee(), latency_model=latency)
engine.add_strategy(Buyer(StrategyConfig()))
engine.run()
print("latency calls:", latency.calls)
engine.dispose()
```

Output: `fill ts_event: 1000001 commission: 1.25 USD` (submitted at `ts=1`,
filled at the next quote after the 1 ms delay) and
`latency calls: [('SubmitOrder', 1)]`. Failure probes on the same wheel:
`latency_model=object()` raised `TypeError: Cannot convert object to LatencyModel`
at `add_venue`; a model whose `get_insert_latency` returns `True` raised
`RuntimeError` from `run()` (`Latency model failed`); a model overriding only
`get_insert_latency` ran to completion when only insert commands occurred;
`use_message_queue=False` filled at `ts_event` 1 (latency bypassed).

## Simulation modules

A related extension point that processes exchange state and returns account
adjustments rather than answering a single calculation. Wheel exports in
`nautilus_trader.backtest`: `SimulationModule` (methods `pre_process`,
`process`, `acknowledge`, `reset`, `log_diagnostics`),
`FXRolloverInterestModule(records)`, and `CfdSwapModule(rates,
rollover_hour=17, rollover_minute=0, triple_roll_weekday=5,
rollover_time_zone='UTC')`. Contract: pinned
[simulation-modules.md](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/backtesting/simulation-modules.md)
(not researched here).

## Rust-only material

The `<Family>Model` traits, `<Family>ModelAny` enums, `<Family>ModelHandle`
trait objects and dispatch trade-offs ([L148-L184](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/behavioral_models.md#L148-L184))
are **Rust-only**. The open-source distribution provides **no runtime native
model plugins**; native models are composed at compile time
([L186-L194](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/behavioral_models.md#L186-L194);
see [native plugins](../native-plugins.md)).

## Questions for the navigator

- Which fill, fee, margin and latency models represent the venue being modeled, and with which parameters/seed?
- Should runs be independent? (A custom Python model instance is shared by config copies and keeps state across runs and `engine.reset()`.)
- `BacktestVenueConfig` (always queued) or `add_venue` with or without the message queue?
- Is a fill/latency assumption being mistaken for live behavior?

## Pitfalls

- Treating simulated fills/latency as evidence about a live venue.
- Reusing a stateful custom model (RNG, replay state) across runs unintentionally.
- Implementing only some `LatencyModel` methods: the contract requires all three; the run only happened to
  complete because no update or delete command occurred. Returning booleans or non-`int` delays fails `run()`.
- `use_message_queue=False` silently bypassing the latency model.
- Copying the docs' example probabilities, rates or delays as policy.
- `FixedFeeModel` exposes both `charge_commission_once` and `change_commission_once` on the wheel and stub; the page does not explain the second (not researched).

## Checklist

- [ ] Each model family and its parameters approved by the navigator.
- [ ] Fresh model instances (or explicit reset) for independent runs.
- [ ] Custom models implement the full contract and return valid types.
- [ ] Tests assert fills/commissions/timestamps produced by the agreed model, in a backtest.
