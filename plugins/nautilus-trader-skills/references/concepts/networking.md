# Networking: shared HTTP, WebSocket, and TCP transports

Source:
[networking.md](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/networking.md),
the [network stub](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/network/__init__.pyi),
the [HTTP module docs](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/crates/network/src/http/mod.rs#L32-L45),
and the [rc11 release notes](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/RELEASES.md#L41).
For a mutable overview, see the current
[Networking documentation](https://nautilustrader.io/docs/latest/concepts/networking/);
the pinned revision above remains authoritative for this reference.
Evidence level: **source read**; the small Python surface below was
**introspected on the `2.0.0rc11` wheel** and one config was constructed
offline. No connection, proxy, TLS, or reconnect behavior was executed
([provenance](../provenance.md), [validation](../validation.md)).

## What it is and when it matters

`nautilus-network` is a **Rust crate**. Its `HttpClient`, `WebSocketClient`,
`SocketClient`, `RateLimiter`, `RetryManager`, `SocketStateSink`, reconnect
handles, and the TCP options are **Rust-only**: none is exported to Python.
The Python package `nautilus_trader.network` exports only `TransportBackend`
(`TUNGSTENITE`, `SOCKUDO`). Python users meet this layer indirectly:

- through adapter config fields (for example Binance exposes `proxy_url`,
  `transport_backend`, `base_url_http`, `base_url_ws`, `max_retries`,
  `retry_delay_initial_ms`, `retry_delay_max_ms`; fields vary per adapter — check
  the adapter's config signature, see [adapters](adapters.md));
- through process environment (`HTTP_PROXY`/`HTTPS_PROXY`/`ALL_PROXY`/`NO_PROXY`,
  `NAUTILUS_HTTP2_ADAPTIVE_WINDOW`);
- through `SocketStateChanged` events and `reconnect_socket(...)` on actors
  ([live](live.md)).

It matters when diagnosing disconnects, rate-limit bans, unknown command
outcomes, proxy routing, or large downloads.

## Key semantics (source read)

| Area | Contract | Upstream |
| --- | --- | --- |
| HTTP quotas | GCRA limiter, default + per-key quotas; shared limiters give process-wide budgets | [L47-L57](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/networking.md#L47-L57) |
| HTTP retries | HTTP status errors are returned, not retried. Transport retries only for requests canceled before transmission on reused connections and HTTP/2 `GOAWAY(NO_ERROR)`/`REFUSED_STREAM` (two retries). Which venue errors are safe to retry is the adapter's decision | [L72-L93](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/networking.md#L72-L93) |
| Proxy | Ambient proxy env vars honored by default; `NO_PROXY` bypasses; explicit `proxy_url` wins; WebSocket SOCKS unsupported and never falls back to direct | [L72-L93](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/networking.md#L72-L93), [L276-L294](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/networking.md#L276-L294) |
| Response bounds | 100 MiB received/decoded defaults; HTTP/2 fixed 16 MiB stream / 32 MiB connection windows; env `NAUTILUS_HTTP2_ADAPTIVE_WINDOW=true` switches, any value other than `true`/`false` fails client build | [L95-L133](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/networking.md#L95-L133) |
| WebSocket modes | Handler mode: internal reader, reconnect with backoff+jitter, unlimited attempts by default. Stream mode: caller-owned, no reconnect | [L261-L274](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/networking.md#L261-L274) |
| Liveness | Heartbeat timeout defaults to three heartbeat intervals when a heartbeat is set; separate idle timeout only counts text/binary data; zero rejected | [L313-L329](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/networking.md#L313-L329) |
| Reconnect throttle | After 3 attempts in a rolling 2-minute window, each further attempt waits at least 1 s | [L365-L375](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/networking.md#L365-L375) |
| Send semantics | A send returns after enqueue: **success does not prove delivery**. Reconnect buffer is in-memory FIFO, not durable or exactly-once. A timed-out bound write has **undetermined** delivery: never retry blindly | [L400-L423](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/networking.md#L400-L423) |
| Writer capacity | 1,024 messages by default (count, not bytes); full -> `SendError::BufferFull` | [L425-L432](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/networking.md#L425-L432) |
| Raw TCP | Suffix framing; 10 MiB unterminated-frame cap; `connection_max_retries` counts total attempts; replay then buffered drain before the reader starts | [L496-L587](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/networking.md#L496-L587) |
| TCP options | `TCP_NODELAY`, keepalive, Linux `TCP_USER_TIMEOUT`: dead-peer detection in about one minute as a backstop | [L596-L621](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/networking.md#L596-L621) |
| State sink | `Connected`/`Disconnected` availability edges only; no events for failed attempts, exhaustion, or deliberate disconnect | [L377-L398](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/networking.md#L377-L398) |

The benchmark tables upstream are machine-specific measurements; do not cite them
as guarantees for a consumer deployment.

### rc11: `NO_PROXY` CIDR parsing

The release note states `NO_PROXY` CIDR handling changed with an `ipnet`
upgrade (lockfile: `ipnet` 2.12.3): **drop IPv4 leading zeros**, and an IPv6
`::` must omit at least one group
([RELEASES.md L41](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/RELEASES.md#L41),
[Cargo.lock](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/Cargo.lock#L4820-L4822)).
Inference, not verified: an entry such as `010.0.0.0/8`, or an IPv6 CIDR whose
`::` stands for no omitted group, may stop matching, so traffic could go through
the proxy instead of bypassing it. Source read only; not executed (requires a
proxy and network).

## Python API surface (introspected on the wheel)

| API | Observed |
| --- | --- |
| `nautilus_trader.network` | exports only `TransportBackend` |
| `TransportBackend` | members `TUNGSTENITE`, `SOCKUDO` |
| `BinanceDataClientConfig` (example adapter) | `(product_type=None, environment=None, base_url_http=None, base_url_ws=None, api_key=None, api_secret=None, spot_market_data_mode=None, instrument_provider=None, update_instruments_interval_mins=None, instrument_status_poll_secs=None, proxy_url=None, recv_window_ms=None, us=False, transport_backend=None, max_retries=None, retry_delay_initial_ms=None, retry_delay_max_ms=None, book_snapshot_timeout_secs=None, use_usdm_raw_trades=False)` |
| `DataActor.reconnect_socket` (`nautilus_trader.common`) | `(self, /, client_id, endpoint)`; see [live](live.md) |

`HttpClient`, `WebSocketClient`, `SocketClient`, `WebSocketConfig`,
`SocketConfig`, `RetryManager`, `InitialConnectRetryPolicy`: **Rust-only** (not
present in the wheel's `nautilus_trader.network`).

## Example

Select network-related adapter fields offline. Executed on the 2.0.0rc11 wheel.

```python
from nautilus_trader.adapters.binance import BinanceDataClientConfig, BinanceProductType
from nautilus_trader.network import TransportBackend

print(TransportBackend.TUNGSTENITE, TransportBackend.SOCKUDO)
config = BinanceDataClientConfig(
    product_type=BinanceProductType.USD_M,
    transport_backend=TransportBackend.TUNGSTENITE,  # navigator's choice
    proxy_url=None,  # None: ambient HTTP(S)_PROXY / NO_PROXY apply (source read)
)
print(config.transport_backend, config.has_proxy_url)  # TUNGSTENITE False
```

Stub vs wheel: the stub declares `TransportBackend(enum.Enum)`, but on the
wheel it is not an `enum.Enum` subclass and is not iterable
(`for m in TransportBackend` raises `TypeError`); access members by name.
`proxy_url` is accepted by the constructor but not readable back (no attribute);
the config exposes `has_proxy_url` instead.

Not executed: any request, connection, proxy, mTLS, or reconnect scenario
(requires network access). The Rust `cargo nextest` commands upstream belong to
the NautilusTrader repository, not to a Python consumer project.

## Questions for the navigator

- Which proxy policy applies: ambient environment, explicit `proxy_url`, or
  none? Who controls the process environment?
- Which WebSocket backend, and is the adapter's default acceptable?
- Which adapter retry/backoff fields are set, and which venue operations are
  safe to retry? The driver does not choose retry policy.
- What does the application do on `Disconnected`, reconnect exhaustion (no
  extra event), or an undetermined send?
- Are large downloads expected (body limits, adaptive windows)?

## Pitfalls

- Treating a successful send or `Connected` as proof of delivery, auth, or
  subscription recovery.
- Retrying an order operation after an ambiguous transport failure; use
  reconciliation evidence instead (see [live](live.md)).
- Assuming reconnect exhaustion emits an event: it does not.
- Expecting a SOCKS proxy to work for WebSocket, or a direct fallback when
  `proxy_url` is set.
- Copying `NO_PROXY` entries with IPv4 leading zeros from older setups (rc11).
- Assuming Rust network types are importable from Python.

## Checklist

- [ ] Proxy and `NO_PROXY` entries reviewed for rc11 parsing.
- [ ] Backend, retry, and timeout fields chosen by the navigator per adapter.
- [ ] Socket state handling agreed (see [live](live.md), [actors](actors.md)).
- [ ] No network operation run without explicit authorization.
- [ ] Deterministic network testing is upstream Rust work; see [dst](dst.md).
