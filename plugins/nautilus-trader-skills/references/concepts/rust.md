# Rust: native crates, feature flags, and the capability matrix

Source:
[rust.md](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/rust.md),
the workspace [`Cargo.toml`](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/Cargo.toml)
(`version = "0.70.0"`, `rust-version = "1.100.1"`), the
[`nautilus-model` manifest](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/crates/model/Cargo.toml)
and the [`nautilus-backtest` manifest](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/crates/backtest/Cargo.toml).
For a mutable overview, see the current
[Rust documentation](https://nautilustrader.io/docs/latest/concepts/rust/);
the pinned revision above remains authoritative for this reference.
Evidence level: **source read** (pinned files). Nothing on this page is executed on the Python
wheel: Rust code and crate manifests are **not executed**. The only wheel checks are Python-side
presence checks for the matrix rows and adapter modules, reported below
([provenance](../provenance.md), [validation](../validation.md)).

## What it is / when it matters

NautilusTrader has a complete Rust implementation under `crates/`. Rust is the path for a
deployment without a Python runtime, or when you need native traits and crate-level control.
Python runs user components on the same Rust engine through PyO3. Read this page to decide which
path a project takes and which features it must enable; for Python composition read
[Python](python.md).

:::warning
Source warns the Rust API is under active development: method signatures and trait requirements may
change between releases.
:::

## Choosing a path

| Question | Rust | Python |
| --- | --- | --- |
| Runtime | No Python runtime | CPython with the wheel |
| Authoring | Traits and crates | Subclasses of PyO3 base classes |
| Use when | Latency-sensitive or Python-free deployments | Rapid strategy work, analysis, Python ecosystem |

Both paths share the domain model and engines. The source describes the Rust path as offering all
core trading functionality; the matrix below shows the exceptions.

## Capability matrix

Rust column from the source. Python column verified on the wheel (presence check only; no behavior run).

| Component | Source Rust | Source Python | Wheel check (Python) |
| --- | --- | --- | --- |
| Strategy | ✓ | ✓ | `Strategy` in `nautilus_trader.trading` |
| Actor | ✓ | ✓ | `DataActor` in `nautilus_trader.common` |
| DataEngine | ✓ | ✓ | **Not a runtime class**; only `DataEngineConfig` exported |
| ExecutionEngine | ✓ | ✓ | **Not a runtime class**; only `ExecutionEngineConfig` exported |
| RiskEngine | ✓ | ✓ | **Not a runtime class**; only `RiskEngineConfig` exported |
| BacktestEngine | ✓ | ✓ | `nautilus_trader.backtest.BacktestEngine` |
| BacktestNode | ✓ | ✓ | `nautilus_trader.backtest.BacktestNode` |
| LiveNode | ✓ | ✓ | `nautilus_trader.live.LiveNode` |
| OrderEmulator | ✓ | ✓ | **Not a runtime class**; only `OrderEmulatorConfig` exported |
| Matching engine | ✓ | ✓ | **No class by that name**; simulation reached through `BacktestEngine.add_venue` |
| Portfolio | ✓ | ✓ | `LiveNode.portfolio` present; `BacktestNode` has no `portfolio` (use `get_engine_portfolio`) |
| Accounts | ✓ | ✓ | `CashAccount`, `MarginAccount`, `BettingAccount`, `WalletAccount` in `nautilus_trader.model` |
| Cache | ✓ | ✓ | `LiveNode.cache` present; `BacktestNode` has no `cache` (use `get_engine_cache`) |
| MessageBus | ✓ | ✓ | `MessageBus` in `nautilus_trader.common` |
| Data catalog | ✓ | ✓ | `ParquetDataCatalog` in `nautilus_trader.persistence` |
| Indicators | ✓ | ✓ | `ExponentialMovingAverage` in `nautilus_trader.indicators` |
| Exec algorithms | TWAP | TWAP | **No TWAP class exported**; `ExecutionAlgorithm` base only |
| Controller | - | ✓ | `Controller` in `nautilus_trader.trading` |
| Tearsheets | - | ✓ | `create_tearsheet` in `nautilus_trader.analysis`; no `Tearsheet` class |

Discrepancies to resolve before relying on a row:

- **Engines and matching engine rows.** The source marks the Python column ✓, but on the wheel these
  components are configs or not exported by name. The Python path reaches them through config and
  `BacktestEngine`/`LiveNode`, not by importing the engine.
- **TWAP.** The matrix lists TWAP for both paths. No TWAP class is exported to Python on the wheel.
- **Controller** row is marked `-` for Rust; the source explains that the registration path is
  Python-only.

## Adapters

The source adapter table lists Architect AX, Betfair, Binance, Blockchain, Bybit, Coinbase, Databento,
Deribit, Derive, dYdX, Hyperliquid, Interactive Brokers, Kraken, Lighter, OKX, Polymarket, Sandbox, and
Tardis, all ✓ for both paths. On the wheel, the 18 adapter modules import successfully from
`nautilus_trader.adapters`. This verifies import only, not connectivity or venue behavior; live
venues were not contacted.

## Feature flags

| Flag | Crate | Effect (source) | Manifest check |
| --- | --- | --- | --- |
| `high-precision` | `nautilus-model` | 16-digit fixed precision (default is 9). | Feature present in `crates/model/Cargo.toml`. |
| `test-support` | `nautilus-model` | Test fixtures, builders, specs, and defaults. | Feature present. |
| `examples` | `nautilus-trading` | Example strategies (`EmaCross`, `GridMarketMaker`). | Feature present in the trading crate. |
| `streaming` | `nautilus-backtest` | Catalog-based data streaming through `BacktestNode`. | Feature present in `crates/backtest/Cargo.toml`. |
| `defi` | `nautilus-model` | DeFi data types. Implies `high-precision`. | `defi = ["alloy-primitives", "high-precision"]` in `crates/model/Cargo.toml`. |

Value-type consequences of `high-precision` are in [overview](overview.md#value-types-and-precision-mode).

## Crate version

The source's Cargo snippets pin `nautilus-* = "0.67"`. The pinned workspace is `version = "0.70.0"`.
The MSRV `1.100.1` in the source matches the pinned `rust-version`. Treat the 0.67 snippet as
**documentation drift** and check the version against the workspace before adding a dependency.

## Example paths (pinned repo)

Examples referenced by the source exist at the pinned commit (existence check only; not run):

- `crates/backtest/examples/engine_ema_cross.rs` (`engine-ema-cross`, feature `examples`)
- `crates/backtest/examples/node_ema_cross.rs` (`node-ema-cross`, features `examples` and `streaming`)
- `crates/backtest/examples/tardis_option_chain.rs` (`tardis-option-chain`)
- `crates/trading/src/examples/strategies/` (ema_cross, grid_mm, orderbook_imbalance, and others)

## Rust-only features

These exist in Rust only. Do not present them as Python APIs:

- Native traits: `DataActorNative`, `StrategyNative`, `ExecutionAlgorithmNative` (source sections
  "Native traits" and "Core wiring macros").
- `#[global_allocator]` setup for the memory allocator (source "Memory allocator" section).
- Pure Rust runtime with no Python dependency.

Source how-to guides for these paths: `docs/how_to/write_rust_actor.md`,
`docs/how_to/write_rust_strategy.md`, `docs/how_to/run_rust_backtest.md`, and
`docs/how_to/run_rust_live_trading.md`, at the pinned commit.

## Built-in examples from Python

The source describes `add_builtin_strategy` and `add_builtin_actor` as bundled-example
registration, not an extension path. On the wheel these config classes exist:
`GridMarketMakerConfig`, `EmaCrossConfig`, `OrderBookImbalanceConfig`, `CompositeMarketMakerConfig`,
`DeltaNeutralVolConfig`, `ExecTesterConfig`, `HurstVpinDirectionalConfig` in `nautilus_trader.trading`,
and `DataTesterConfig` in `nautilus_trader.testkit`. This page does not execute them; the
Python-side registration is described in [Python](python.md).

## Code (not executed)

Dependency snippet from the source's Project setup, with the version discrepancy noted above:

```toml
# Not executed: source snippet; version 0.67 differs from the pinned workspace 0.70.0.
[dependencies]
nautilus-backtest = "0.67"
nautilus-model = { version = "0.67", features = ["test-support"] }
nautilus-trading = { version = "0.67", features = ["examples"] }
```

## Pitfalls

- Pinning `0.67` in a project copied from the source snippet against a `0.70.0` workspace.
- Assuming a Python matrix row is importable by name when the wheel exports only its config.
- Treating Rust feature flags as Python options. Python wheels ship a fixed build; check the wheel's
  precision mode.
- Expecting the Rust API to be stable across releases; the source warns it is under active development.

## Questions for the navigator before choosing

- Must the deployment run without a Python runtime? If yes, the Rust path is the only option.
- Which precision mode is required for the venue's prices and quantities? Enabling `high-precision`
  changes value bounds and is the navigator's decision.
- Which crate version is the project pinned to, and is the 0.67 snippet a pinned intent or drift?

## Checklist

- [ ] Path (Rust or Python) chosen from the capability matrix, not from the row labels alone.
- [ ] Crate version checked against the workspace.
- [ ] Feature flags listed with their precision effect.
- [ ] Rust code treated as not executed unless the project builds and runs it.
