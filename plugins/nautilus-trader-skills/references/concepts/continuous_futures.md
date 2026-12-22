# Continuous futures: adjusted roll series

Source:
[continuous_futures.md](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/continuous_futures.md),
the [transition parser](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/crates/data/src/engine/requests.rs#L383-L634),
the [`ContinuousFutureAdjustmentType` stub](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/model/__init__.pyi#L8373-L8394)
and the Python [`subscribe_bars`](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/crates/common/src/python/actor.rs#L1762-L1777)/[`request_bars`](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/crates/common/src/python/actor.rs#L2760-L2801) bindings.
For a mutable overview, see the current
[Continuous Futures documentation](https://nautilustrader.io/docs/latest/concepts/continuous_futures/);
the pinned revision above remains authoritative for this reference.
Evidence level: **source read**, with the enum, bar-type parsing, and
`request_bars`/`subscribe_bars` signatures **introspected on the `2.0.0rc11`
wheel**; no continuous-future request or subscription was executed and no
upstream test was run ([provenance](../provenance.md), [validation](../validation.md)).
Segment contracts: see the [FuturesContract sheet](instruments/futures_contract.md).

## What it is / when it matters

A continuous future is a **target `BarType`** on a root ID (e.g. `ES.XCME`) plus
an **explicit, caller-supplied list of roll transitions** passed in `params` of
`request_bars` or `subscribe_bars`. The data engine selects the real contract
per time segment, applies a cumulative adjustment at bar-builder ingress, and
aggregates normally. It matters for long-horizon backtests, indicators, and
signals that must not see artificial roll gaps.

**The engine never discovers rolls, chooses contracts, or infers roll prices.**
Roll schedule and roll prices are navigator decisions and data inputs.

## Adjustment modes

`ContinuousFutureAdjustmentType` (Python enum; `is_backward`, `is_ratio`):

| Mode | Operation | Zero-adjustment anchor | Cumulative at segment k of N |
| --- | --- | --- | --- |
| `BACKWARD_SPREAD` (default) | add | last contract | Σ i∈[k,N) (post−pre) |
| `FORWARD_SPREAD` | add | first contract | Σ i∈[0,k) (pre−post) |
| `BACKWARD_RATIO` | multiply | last contract | Π i∈[k,N) (post/pre) |
| `FORWARD_RATIO` | multiply | first contract | Π i∈[0,k) (pre/post) |

Spread modes stay exact (fixed-point add); ratio modes go through `f64` and
require strictly positive prices
([Limitations](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/continuous_futures.md#L281-L287)).

## Inputs and validation

Keys in `params` ([Inputs](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/continuous_futures.md#L37-L111)):

| Key | Rule |
| --- | --- |
| `continuous_future_transitions` | Non-empty list; each row has `transition_time_ns` (non-negative int, strictly increasing), `pre_instrument_id`, `post_instrument_id` (same venue as target; row i post == row i+1 pre), finite `pre_price`/`post_price` (positive for ratio). |
| `continuous_future_adjustment_mode` | Optional; parses as the enum; default `BACKWARD_SPREAD`. |
| `last_post_instrument_id` / `first_pre_instrument_id` | Optional bounds; must appear in the chain; restrict which transitions contribute, not which segments are fetched. |

Prices are parsed as `Decimal` from a JSON string or number
([`parse_transition_price`](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/crates/data/src/engine/requests.rs#L622-L634));
strings avoid float rounding in the Python dict. Validation fails before any
aggregator starts.

The target must be **internally aggregated**; an externally aggregated bar type
can be the per-segment source (`…-INTERNAL@…-EXTERNAL`). Source resolution:
external composite → bars; else `LAST` → trades; `BID/ASK/MID` → quotes.

## Segments, flows, and target instrument

- Segment 0 runs on the first `pre`, segment k on `transitions[k].pre`, the last
  on the final `post`
  ([Segments](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/continuous_futures.md#L160-L172)).
- **Request path**: one child request per segment (catalog first, then client);
  adjusted bars are written to the **cache**; the completion response carries
  no combined bar list. Multi-level `bar_type` sequences adjust only the primary
  level.
- **Subscription path**: one active source; a time alert rolls to the next
  segment; adjusted bars are published on the message bus.
- A roll inside an in-progress bar keeps the old offset for earlier input and
  applies the new offset only to later input.
- If the root ID is not cached, the engine clones the first segment's
  `FuturesContract` (new `id`/`raw_symbol`, zeroed activation/expiration). If
  that segment is missing or not a `FuturesContract`, it only warns: register
  the continuous instrument yourself.

## Python API surface (introspected on the wheel)

| Member | Signature |
| --- | --- |
| `DataActor.request_bars` | `(bar_type, start=None, end=None, limit=None, client_id=None, params=None, callback=None)`; `bar_type` may be a sequence (binding) |
| `DataActor.subscribe_bars` | `(bar_type, client_id=None, params=None)`; sequence accepted; targets share `params` |
| `ContinuousFutureAdjustmentType` | `from_str(data)`, `variants()`, `is_backward`, `is_ratio` |
| `BarBuilder.set_adjustment` | **Rust-only**: no `BarBuilder` export found anywhere in the wheel |

## Example: target bar type and params

Executed on the 2.0.0rc11 wheel (builds inputs only; no engine).

```python
from nautilus_trader.model import BarType, ContinuousFutureAdjustmentType as Adj

target = BarType.from_str("ES.XCME-1-MINUTE-LAST-INTERNAL@1-MINUTE-EXTERNAL")
print(target.instrument_id, target.is_composite(), target.is_internally_aggregated())  # ES.XCME True True
print(target.composite())  # ES.XCME-1-MINUTE-LAST-EXTERNAL
mode = Adj.from_str("BACKWARD_SPREAD")
print(mode.is_backward, mode.is_ratio)  # True False

params = {
    "continuous_future_transitions": [{
        "transition_time_ns": 1773671460000000000,
        "pre_instrument_id": "ESH26.XCME",
        "post_instrument_id": "ESM26.XCME",
        "pre_price": "6001.00",
        "post_price": "5995.50",
    }],
    "continuous_future_adjustment_mode": mode.name,
}
```

The transition values above are the guide's illustration, not a roll policy.
Not executed: `self.request_bars(target, start=…, params=params)` inside a
registered actor (needs segment data in a catalog or a client).

## Questions for the navigator

- Which roll rule and data source define `transition_time_ns`, `pre_price`, and
  `post_price`? Who maintains the table?
- Spread or ratio? Backward (recent prices real) or forward (early prices real)?
- Bounds (`last_post_instrument_id`/`first_pre_instrument_id`) needed?
- Request (cache) or subscription (message bus) consumption?
- Is the continuous root instrument pre-registered or auto-synthesized?

## Pitfalls

- Expecting the engine to choose rolls or prices.
- Using an externally aggregated target, or a price type other than
  `LAST/BID/ASK/MID` for internal sources.
- Reading the request completion response as the adjusted bars (they are in the
  cache).
- Ratio mode with high-precision instruments (`f64` path) or non-positive prices.
- Backward-adjusted history shifting when a new transition is appended (follows
  from the anchor being the last contract).
- One `subscribe_bars` call with targets needing different chains (params are shared).

## Checklist

- [ ] Transition table sourced and approved by the navigator.
- [ ] Mode and bounds chosen explicitly.
- [ ] Segment contracts and their data available (catalog/client).
- [ ] Root instrument present or auto-synthesis precondition met.
- [ ] Consumers know whether bars arrive via cache (request) or bus (subscribe).
