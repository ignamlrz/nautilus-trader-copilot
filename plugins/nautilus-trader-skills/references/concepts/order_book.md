# Order book: public depth and own orders

Source:
[order_book.md](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/order_book.md),
the [model stubs for `OrderBook`](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/model/__init__.pyi#L4251-L4357)
and [`OwnOrderBook`](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/model/__init__.pyi#L5566-L5617),
the [book subscription stubs](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/common/__init__.pyi#L666-L692),
and the [Python book binding](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/crates/model/src/python/orderbook/book.rs#L270-L295).
For a mutable overview, see the current
[Order Book documentation](https://nautilustrader.io/docs/latest/concepts/order_book/);
the pinned revision above remains authoritative for this reference.
Evidence level: **source read**, with the signatures below **introspected on
the `2.0.0rc11` wheel** and the examples executed on that wheel; no upstream
test was run and no subscription ran inside an engine
([provenance](../provenance.md), [validation](../validation.md)).

## What it is / when it matters

`OrderBook` is the Rust-implemented public depth for one instrument;
`OwnOrderBook` tracks your working orders so filtered views can subtract them.
It matters for depth-aware signals, fill estimation, market making, and
binary-outcome parity. Cache access (`cache.order_book`, `cache.own_order_book`)
is covered in [cache](cache.md); subscription mechanics in [actors](actors.md).

| `BookType` | Semantics |
| --- | --- |
| `L3_MBO` | Per order, keyed by order ID; one level per ID per side; a repeated ID at a new price moves it. |
| `L2_MBP` | One aggregated entry per price. |
| `L1_MBP` | Top of book only; quotes, trades, and bars can also drive it. |

## Subscriptions and managed books

| Method (DataActor/Strategy, introspected) | Handler |
| --- | --- |
| `subscribe_book_deltas(instrument_id, book_type, depth=None, client_id=None, managed=False, params=None)` | `on_book_deltas(deltas)` |
| `subscribe_book_depth(instrument_id, book_type, depth=None, client_id=None, managed=False, params=None)` | `on_book_depth(depth)` |
| `subscribe_book_at_interval(instrument_id, book_type, interval_ms, depth=None, client_id=None, params=None)` | `on_book(book)` |
| `request_book_snapshot(instrument_id, depth=None, client_id=None, params=None, callback=None)` | request response |

Semantics from
[Managed books and shared subscriptions](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/order_book.md#L66-L89):

- One cached book per instrument; its update source is deltas **or** depth.
- Deltas and interval subscriptions can share a delta-managed book. A
  **managed** depth subscription conflicts with managed deltas or an interval
  subscription for the same instrument and is rejected.
- `managed=False` depth callbacks do not update the cached book. Interval
  delivery publishes the cached book on a timer and is not updated by
  `OrderBookDepth`; for depth-only replay use `on_book_depth`.
- Consumers sharing a source must agree on client, book type, depth, and
  params; `depth=None` means adapter default, not a wildcard.
- During an outage the interval timer can keep publishing the last book.

## Python API surface (introspected on the wheel)

| Member | Signature / result |
| --- | --- |
| `OrderBook` | `(instrument_id, book_type)` |
| `apply_delta` / `apply_deltas` / `apply_depth` | `(delta)` / `(deltas)` / `(depth)` |
| `add` / `update` / `delete` | `(order, flags, sequence, ts_event)` |
| `clear` / `clear_bids` / `clear_asks` | `(sequence, ts_event)` |
| `best_bid_price` / `best_ask_price` | `()` -> `Price` or `None` |
| `best_bid_size` / `best_ask_size` | `()` -> `Quantity` or `None` |
| `spread` / `midpoint` | `()` -> `float` or `None` |
| `get_avg_px_for_quantity`, `get_worst_px_for_quantity`, `get_avg_px_qty_for_exposure` | `(qty, order_side)` |
| `get_quantity_for_price` | `(price, order_side)` |
| `get_quantity_at_level` / `get_all_crossed_levels` | `(price, order_side, size_precision)` / `(order_side, price, size_precision)` |
| `simulate_fills` | `(order)` |
| `bids` / `asks` / `bids_to_dict` / `asks_to_dict` | `(depth=None)` |
| `bids_filtered_to_dict` / `asks_filtered_to_dict` / `filtered_view` | `(…, own_book=None, status=None, accepted_buffer_ns=None, ts_now=None)` (plus `depth`) |
| `group_bids` / `group_asks` (and `_filtered`) | `(group_size, depth=None, …)` |
| `check_integrity` | `()`; raises `RuntimeError` when crossed or level-invalid |
| `pprint` | `(num_levels=3, group_size=None)` -> `str` |
| `sequence`, `ts_last`, `update_count` | properties |
| `OwnOrderBook` | `(instrument_id)`; `add/update/delete(order)`, `is_order_in_book(client_order_id)`, `bid_quantity/ask_quantity(status=None, depth=None, group_size=None, accepted_buffer_ns=None, ts_now=None)`, `audit_open_orders(open_order_ids)`, `combined_with_opposite(opposite)` |
| `OwnBookOrder` | `(trader_id, client_order_id, side, price, size, order_type, time_in_force, status, ts_last, ts_accepted, ts_submitted, ts_init, venue_order_id=None)` |

## Integrity and ordering semantics

From [Integrity checks](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/order_book.md#L127-L168):

- Integrity is an **explicit** check, never run by applying a delta. L1: at most
  one level per side; L2: one order per level; all: bid must not exceed ask
  (locked is valid).
- Side-less deltas with nonzero order ID resolve side from the ladder cache;
  unresolvable `Add` errors, `Update`/`Delete` are skipped.
- Out-of-order deltas and depth snapshots are **applied, not rejected**; only
  `ts_last` and `sequence` metadata are protected (stale updates warn). A full
  clear without `F_SNAPSHOT` resets the sequence high-water; snapshot-flagged
  and side clears keep it. Stale quotes/trades on an L1 book are skipped.

## Own order book

Engines maintain own books when `manage_own_order_books` is enabled (choice for
the navigator). Eligible orders have a price, are not `IOC`/`FOK`, and are not
held by the emulator; terminal statuses remove entries. `filtered_view` returns
a new `OrderBook` with own sizes subtracted. `accepted_buffer_ns` requires
`ts_now` and applies regardless of status, so combine it with `status`.
`combined_with_opposite` maps a complementary binary outcome via `1 - p`; it
cannot verify the two instruments really are complementary
([Binary markets](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/order_book.md#L298-L332)).

## Examples

Build an L2 book, apply deltas, query top of book. Executed on the 2.0.0rc11 wheel.

```python
from nautilus_trader.model import (BookAction, BookOrder, BookType, InstrumentId, OrderBook,
    OrderBookDelta, OrderBookDeltas, OrderSide, Price, Quantity)

iid = InstrumentId.from_str("AUD/USD.SIM")
book = OrderBook(iid, BookType.L2_MBP)

def delta(side, px, sz, seq):
    order = BookOrder(side, Price.from_str(px), Quantity.from_str(sz), 0)
    return OrderBookDelta(iid, BookAction.ADD, order, 0, seq, seq, seq)

book.apply_deltas(OrderBookDeltas(iid, [
    delta(OrderSide.BUY, "0.70000", "100000", 1),
    delta(OrderSide.BUY, "0.69990", "200000", 2),
    delta(OrderSide.SELL, "0.70010", "150000", 3),
    delta(OrderSide.SELL, "0.70020", "300000", 4),
]))
print(book.best_bid_price(), book.best_ask_price(), book.midpoint())  # 0.70000 0.70010 0.70005
print(book.get_avg_px_for_quantity(Quantity.from_str("200000"), OrderSide.BUY))  # 0.700125
print(book.get_quantity_for_price(Price.from_str("0.70020"), OrderSide.BUY))  # 450000.0
print(book.check_integrity(), book.update_count, book.sequence)  # None 4 4
```

`spread()` printed `9.999999999998899e-05`: it is a float, not a `Price`.

Own order subtraction, continuing the previous block. Executed on the
2.0.0rc11 wheel.

```python
from nautilus_trader.model import (ClientOrderId, OrderStatus, OrderType, OwnBookOrder,
    OwnOrderBook, TimeInForce, TraderId)

own = OwnOrderBook(iid)
own.add(OwnBookOrder(TraderId("TRADER-001"), ClientOrderId("O-1"), OrderSide.BUY,
    Price.from_str("0.70000"), Quantity.from_str("40000"), OrderType.LIMIT, TimeInForce.GTC,
    OrderStatus.ACCEPTED, 1, 1, 1, 1))
print(book.bids_filtered_to_dict(own_book=own))
# {Decimal('0.70000'): Decimal('60000'), Decimal('0.69990'): Decimal('200000')}
print(book.filtered_view(own_book=own).best_bid_size())  # 60000
```

## Doc-vs-wheel discrepancies

- The guide names `book_check_integrity`; the Python method is
  `OrderBook.check_integrity()`, which raised `RuntimeError("Integrity error:
  orders in cross …")` on a crossed book.
- Rust `bids_filtered_as_map`/`asks_filtered_as_map` are
  `bids_filtered_to_dict`/`asks_filtered_to_dict` in Python.
- The guide says Rust `apply_delta(s)` rejects an instrument mismatch. The
  Python binding calls the **unchecked** variants: on the wheel, applying a
  `EUR/USD.SIM` delta to an `AUD/USD.SIM` book returned `None` and changed the
  book, although the docstring claims an error. Validate instrument IDs yourself
  before applying deltas from Python.
- Rust `pprint(5, None)` examples; Python defaults to `num_levels=3`.

## Questions for the navigator

- Which book type and depth does the venue really provide, and is that enough?
- Deltas, depth, or interval delivery? Managed or unmanaged? Who else shares it?
- Is own-book tracking enabled, and which statuses/buffer define "own" liquidity?
- What to do while the feed is stale or recovering (interval keeps publishing)?
- For binary pairs, what proves the instruments are complementary?

## Pitfalls

- Expecting out-of-order or stale deltas to be rejected.
- Assuming integrity is checked on every update.
- Mixing managed depth with deltas/interval on the same instrument.
- Treating `spread()`/`midpoint()` floats as exact `Price` values.
- Using filtered views without a status filter when `accepted_buffer_ns` is set.

## Checklist

- [ ] Book type, depth, client, and managed flag agreed with the navigator.
- [ ] Handlers handle `None` top-of-book and empty books.
- [ ] Instrument ID validated before Python-side `apply_*`.
- [ ] Explicit `check_integrity()` where the strategy depends on it.
- [ ] Own-book filters (status, buffer, `ts_now`) decided, not defaulted.
