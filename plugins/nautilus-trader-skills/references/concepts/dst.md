# DST: deterministic simulation testing (Rust-only)

Source:
[dst.md](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/dst.md)
and the [networking testing section](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/networking.md#L623-L667).
For a mutable overview, see the current
[DST documentation](https://nautilustrader.io/docs/latest/concepts/dst/);
the pinned revision above remains authoritative for this reference.
Evidence level: **source read**. DST has **no Python API**; the only execution
evidence is an absence check on the `2.0.0rc11` wheel (below). No DST,
madsim, or turmoil test was run ([provenance](../provenance.md), [validation](../validation.md)).

## Scope for a Python consumer

DST is a **Rust-only** testing contract of the NautilusTrader repository. Upstream
states it "runs under a native Rust test harness and does not start a Python
interpreter", and excludes PyO3 bindings, Rust FFI modules, and the
`python/nautilus_trader/` package
([Python and FFI are not in DST scope](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/dst.md#L605-L631)).
User strategies are replayable only when written in Rust or driven by a
Rust-native harness. A Python strategy can vary its command stream (wall clock,
network calls, OS scheduling), so DST **does not guarantee end-to-end replay from
a Python entry point**.

Consequences for pair work in a Python project:

- Do not promise seed-reproducible live runs, or "DST-verified" behavior, for
  Python strategies or adapters.
- Determinism needs for Python tests come from backtests and test clocks; see
  [backtesting](backtesting/index.md) and [python-testing](../python-testing.md).
- Read DST only to understand which Rust-core behaviors (order lifecycle,
  reconciliation, matching, risk, execution state machines) upstream exercises
  under seeded schedules, and their limits.

## Key concepts (source read)

- **Goal**: one seed controls task scheduling, timer firings, and RNG; same
  `(seed, binary hash, configuration hash)` on the same platform gives identical
  observable behavior
  ([contract](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/dst.md#L133-L157)).
- **Layer 1, runtime swap**: under Cargo feature `simulation` **and**
  `RUSTFLAGS="--cfg madsim"`, `nautilus_common::live::dst` re-exports `time`,
  `task`, `runtime` (and partially `signal`) from madsim instead of tokio. Either
  setting alone silently falls back to real tokio.
- **Layer 2, substitution**: wall-clock, monotonic time, randomness, iteration
  order (`IndexMap`/sort), and `biased;` `select!` routed through seams.
- **Static enforcement**: Clippy policy plus the `check-dst-conventions`
  pre-commit hook (7 rules) over 17 in-scope crates; `// dst-ok` marks reviewed
  exceptions
  ([static enforcement](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/dst.md#L194-L272)).
- **Simulated transport**: plaintext HTTP/1.1 and Tungstenite WebSocket over
  madsim streams; HTTPS/WSS, explicit proxies, and Sockudo are rejected in
  simulation
  ([transport](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/dst.md#L274-L310)).
  Turmoil seed soaks for `nautilus-network` are a separate build; combining
  `simulation`+`madsim` with `turmoil` is a compile error.
- **Subscriber order**: equal priority and pattern can order differently across
  processes even with a fixed seed (handler IDs include callback addresses). Use
  distinct priorities or a follow-up event; see [messaging](message_bus.md) and
  [callback queueing](callback_queueing.md).

## Limits stated upstream

| Limit | Upstream |
| --- | --- |
| Not cross-platform bitwise: a Linux x86_64 seed may not reproduce on macOS aarch64 | [Platform-scoped](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/dst.md#L633-L637) |
| Direct `libc`, `std::net`, or unrouted RNG in dependencies escape silently | [L639-L648](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/dst.md#L639-L648) |
| TLS, raw sockets, Redis, SQL use real tokio | [Transport scope](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/dst.md#L650-L682) |
| Logging runs on real OS threads; dropped under simulation | [L691-L695](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/dst.md#L691-L695) |
| Adapters outside scope unless an audited slice is recorded in the integration guide | [Adapters](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/dst.md#L697-L707) |
| Verification is seam tests and static checks; complete adapter runs are not compared across fresh processes | [Status](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/dst.md#L747-L750) |

DST complements unit, integration, property, and acceptance tests; it replaces
none of them
([relationship](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/dst.md#L709-L726)).

### Adapter DST contract (Rust adapter authors)

An adapter is DST-compliant only per **claimed path**, with: `simulation` feature
propagation, static-gate coverage, deterministic inputs, controlled async,
stable wire identity, controlled local peers (no venue hosts or credentials), and
a fresh-process transcript proof
([adapter contract](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/dst.md#L175-L192)).
A Python custom adapter ([adapters](adapters.md)) is outside this contract.

## Wheel check

The PyPI wheel is a normal build, not a simulation build. Executed on the
2.0.0rc11 wheel (prints `0` and `0`; `grep -c` exits 1 on zero matches):

```bash
SO=$(python -c "import nautilus_trader,os,glob;print(glob.glob(os.path.dirname(nautilus_trader.__file__)+'/_libnautilus*.so')[0])")
grep -c -a madsim "$SO"; grep -c -a turmoil "$SO"
```

No `dst`, `madsim`, or simulation module exists in `nautilus_trader`
(top-level subpackages listed on the wheel). The upstream `cargo nextest`,
`make pre-flight`, and `scripts/soak-network-turmoil.sh` commands require the
Rust repository checkout and toolchain. Not executed: outside this Python
deliverable's scope.

## Questions for the navigator

- Is the need deterministic replay of a **Python** strategy (not provided by
  DST) or confidence in Rust-core behavior (read upstream evidence)?
- Is Rust-side DST work in scope at all for this project? If yes, which crate or
  adapter path, which platform, and who runs the Rust toolchain?
- Which Python-level determinism is acceptable instead (backtest, test clock)?

## Pitfalls

- Calling a Python node, backtest, or adapter "DST-covered".
- Expecting a seed to reproduce across platforms or across Python-driven runs.
- Assuming network or adapter determinism from the static gate alone.
- Relying on equal-priority subscriber order for correctness.
- Running Rust simulation commands in a consumer project that has no Rust
  checkout.

## Checklist

- [ ] DST labeled Rust-only in any story or test list.
- [ ] Python determinism sourced from backtest/test-clock tools instead.
- [ ] Subscriber ordering made explicit where effects depend on it.
- [ ] Any Rust DST work explicitly authorized and scoped by the navigator.
