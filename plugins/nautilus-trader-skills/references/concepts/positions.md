# Positions: lifecycle, OMS, snapshots, and PnL

Source:
[positions.md](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/positions.md),
the [`Position` stub](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/model/__init__.pyi#L6237-L6337),
the [position event stubs](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/model/__init__.pyi#L6383-L6562),
and [rc11 release notes](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/RELEASES.md#L20-L88).
For a mutable overview, see the current
[Positions documentation](https://nautilustrader.io/docs/latest/concepts/positions/);
the pinned revision above remains authoritative for this reference.
Evidence level: **source read**, with the signatures below **introspected on
the `2.0.0rc11` wheel** and the example executed there; the account-scoped
`EXTERNAL` ID is **source read only**; no upstream position test was run
([provenance](../provenance.md), [validation](../validation.md)).
Portfolio aggregation is in [portfolio](portfolio.md); reports in [reports](reports.md).

## What it is

A `Position` aggregates the fills assigned to one position ID for one open-close
**cycle**: quantity, average prices, realized PnL, commissions, IDs. The
execution engine creates and updates it; strategies read it from the
[cache](cache.md) (`cache.position(position_id)`, `cache.positions(...)`,
`cache.positions_open(...)`, `cache.positions_closed(...)`). Spread
instruments create no positions.

## Lifecycle and OMS ([§L17-L257](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/positions.md#L17-L257))

| OMS | Position IDs | Notes |
| --- | --- | --- |
| `NETTING` | `{instrument_id}-{strategy_id}` (observed: `AUD/USD.SIM-BuySellBuy-000`) | One per instrument+strategy; a zero-crossing fill closes and opens a new cycle |
| `HEDGING` | One per `position_id` | Independent long/short positions; virtual flips get new IDs |
| `UNSPECIFIED` (strategy) | Uses the execution client's OMS | See the pinned [execution guide](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/execution/index.md) |

Strategy and venue OMS may differ (virtual positions); a `NETTING` venue only
shows the net position, and `HEDGING` may raise venue margin. Alignment is a
navigator decision.

**rc11 change, account-scoped `EXTERNAL` IDs**
([RELEASES L44](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/RELEASES.md#L44),
[cache source](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/crates/common/src/cache/mod.rs#L8172-L8196)):
new unclaimed `EXTERNAL` NETTING positions use
`<account_id>:<instrument_id>-EXTERNAL` (reserved characters escaped) instead of
`{instrument_id}-EXTERNAL`; an existing legacy position for the same account is
reused ([resolver](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/crates/common/src/cache/mod.rs#L4298-L4329)).
Do not build these IDs by hand; read them from the cache. Not exercised on the
wheel (needs external fills/reconciliation).

**Closure**: net quantity zero → `FLAT`; closing order ID recorded (empty for
contract-expiration settlement). Live `InstrumentClose` `CONTRACT_EXPIRED`
settles binary options only, emits `PositionClosed` without closing order ID,
and does not change account balances (venue reports stay authoritative).
Backtest/sandbox use simulated expiration fills instead.

**Reversal** (unsplit fill on one `Position`): only the closing part realizes
PnL; `avg_px_open` resets to the fill price, `avg_px_close` to `None`, and
`realized_return` to `0.0` (observed). `realized_pnl`, commissions, and
`peak_qty` stay cumulative. The source (L149-L152) also resets the `buy_qty` /
`sell_qty` counters; they are not Python attributes, so that reset is
source read only. After `FLAT` + reopen, the whole cycle resets.

**Adjustments** (`PositionAdjusted`, `position.adjustments()`): base-currency
commissions on spot currency pairs/FX change quantity (a sale can leave dust
short); funding changes PnL only.

## Snapshotting ([§L259-L324](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/positions.md#L259-L324))

When a fill reopens a closed position under the same ID, the engine archives the
closed cycle. Observed on the wheel (NETTING only):
`cache.position_snapshots(position_id=live_id)` returned the archived cycle,
whose own `id` is generated (`AUD/USD.SIM-BuySellBuy-000-<uuid>`); the live
object then held only the new cycle (`realized_pnl -2.00 USD`, `event_count 1`)
while `Portfolio.realized_pnl` included both (`12.00 USD`). Totals that read
only the live `Position` are therefore incomplete. The source is inconsistent
for HEDGING: L225-L226 says reusing a closed ID archives it, while L274-L275 says
a non-virtual HEDGING flip reuses the ID without archiving. HEDGING was not run
on the wheel, so confirm before relying on either. Separate from this archive,
`snapshot_positions` / `snapshot_positions_interval_secs` publish state
snapshots (persisted only with a backing database).

## Python API surface (introspected)

`Position(instrument, fill)`; methods are `(self, /, ...)`.

| Kind | Members |
| --- | --- |
| PnL/valuation | `unrealized_pnl(last)`, `total_pnl(last)`, `notional_value(price)` (raises `TypeError` for a non-`Price` argument on the wheel; the source also describes a `ValueError` on calculation failure, not reproduced), `calculate_pnl(avg_px_open, avg_px_close, quantity)` |
| Mutation | `apply(fill)`, `apply_adjustment(adjustment)`, `purge_events_for_order(client_order_id)` |
| Collections | `commissions()`, `events()`, `adjustments()`, `trade_ids()`, `client_order_ids()`, `venue_order_ids()`, `is_opposite_side(side)` |
| Serialization | `to_dict()`, static `from_dict(values)` |
| Properties | `id`, `instrument_id`, `account_id`, `strategy_id`, `trader_id`, `opening_order_id`, `closing_order_id`, `side`, `entry`, `quantity`, `signed_qty`, `peak_qty`, `avg_px_open`, `avg_px_close`, `realized_pnl`, `realized_return`, `is_open`, `is_closed`, `is_long`, `is_short`, `ts_init`, `ts_opened`, `ts_last`, `ts_closed`, `duration_ns`, `event_count`, `last_event`, `last_trade_id`, currencies, precisions, `multiplier`, `is_inverse`, `instrument_class`, `is_spot_currency` |

`signed_qty`, `avg_px_open` are `decimal.Decimal` and `avg_px_close` is `Decimal`
or `None` (observed); `realized_return` is a float analytics value. `events`,
`adjustments`,
`commissions`, and the ID collections are **methods** on the wheel (call with
`()`), although the source lists them among properties.

**Position events** `PositionOpened`, `PositionChanged`, `PositionClosed`
(static `create(position, fill, event_id, ts_init)`):

- **rc11: `to_dict()` / `from_dict(values)` added** (RELEASES L80). Verified: a
  `PositionChanged` round trip compared equal.
- **rc11 breaking: Python `peak_qty` removed** from `PositionChanged` and
  `PositionClosed`; use `peak_quantity` (RELEASES L24). Verified: `hasattr(event,
  "peak_qty")` is `False`. `PositionOpened` has neither. `Position.peak_qty`
  itself is unchanged, and the positions report column is still `peak_qty`.

## PnL and precision ([§L326-L564](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/positions.md#L326-L564))

- Realized PnL in the instrument **cost currency** (quote linear, base inverse,
  settlement quanto); commissions only reduce it when in that currency.
  Non-premium inverse positions average opening fills harmonically.
- `unrealized_pnl(price)` uses the price you pass (bid/ask/mid/mark is your
  choice); `FLAT` returns zero.
- Decimal arithmetic (96-bit
  coefficient, scale ≤ 28), midpoint-to-even rounding at 9 (standard) / 16
  (high-precision) decimals; sub-cent PnL is retained. Failed operations leave
  the position unchanged.
- `to_dict()` includes `cost_open`, `cost_close`, `qty_closed`,
  `realized_pnl_remainder` (observed); preserve them when restoring. Payloads
  and EventStore data from older builds are not readable by this format.

## Practical example

Executed on the 2.0.0rc11 wheel, appended to the backtest setup in
[reports](reports.md#practical-examples) (NETTING, BUY → SELL → BUY 100,000 AUD/USD):

```python
from nautilus_trader.core import UUID4
from nautilus_trader.model import Position, PositionChanged, Price

cache = engine.cache
position = cache.position(cache.positions()[0].id)
print(position.id, position.side, position.signed_qty, position.peak_qty, position.avg_px_open)
print(position.realized_pnl, position.commissions(), position.event_count)  # current cycle only
print(position.unrealized_pnl(Price.from_str("0.70080")), position.notional_value(Price.from_str("0.70080")))

archived = cache.position_snapshots(position_id=position.id)  # queried by the live ID
print([(s.id, s.realized_pnl, s.is_closed) for s in archived])  # snapshot has its own generated ID

restored = Position.from_dict(position.to_dict())  # keeps cost basis and PnL remainder
print(restored.realized_pnl, restored.quantity)

event = PositionChanged.create(position, position.last_event, UUID4(), 0)
data = event.to_dict()  # new in rc11 for PositionOpened/Changed/Closed
print(PositionChanged.from_dict(data) == event, event.peak_quantity, hasattr(event, "peak_qty"))
```

Observed: `AUD/USD.SIM-BuySellBuy-000 LONG 100000 100000 0.70062`;
`-2.00 USD [Money(2.00, USD)] 1`; `18.00 USD 70080.00 USD`; one archived
snapshot with `14.00 USD`, closed; `-2.00 USD 100000`; `True 100000 False`.

## Questions for the navigator

- Which OMS for the strategy and for the venue; are virtual positions intended?
- Which price marks unrealized PnL (bid/ask/mid/mark)?
- Must historical cycles (snapshots) be included in the reported totals?
- Are base-currency commissions (dust) or funding relevant to the instrument?
- Will positions be persisted/restored; from which build's data?

## Pitfalls

- Summing `position.realized_pnl` from the live object only (misses archived cycles).
- Hard-coding `{instrument_id}-EXTERNAL`; rc11 IDs are account-scoped.
- Using `event.peak_qty` on `PositionChanged`/`PositionClosed` (removed in rc11).
- Assuming a sale closes to `FLAT` when the commission is paid in the base currency.
- Restoring positions from pre-rc11 payloads or dropping cost/remainder fields.
- Calling Rust-only `try_notional_value()` from Python (absent on the wheel); catch the
  exception `notional_value()` raises (`TypeError` for a non-`Price` argument observed).

## Checklist

- [ ] OMS choice and position-ID expectations agreed with the navigator.
- [ ] PnL totals include snapshots where cycles can reopen.
- [ ] Event consumers use `peak_quantity`; serialization uses `to_dict`/`from_dict`.
- [ ] Price source for unrealized PnL decided.
- [ ] External/reconciled positions read by ID from the cache, not constructed.
