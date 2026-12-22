# Adapters: venue clients, instrument providers, and routing

Source:
[adapters.md](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/adapters.md),
the [Python adapter interface](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/developer_guide/python_adapters.md),
the [Binance stubs](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/adapters/binance/__init__.pyi),
and the [live stubs](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/live/__init__.pyi).
For a mutable overview, see the current
[Adapters documentation](https://nautilustrader.io/docs/latest/concepts/adapters/);
the pinned revision above remains authoritative for this reference.
Evidence level: **source read**, with the signatures below checked against the
`2.0.0rc11` wheel (runtime plus `.pyi` stubs; Rust-backed configs expose only `*args, **kwargs` at runtime) and adapter configs constructed offline. No adapter was
connected, no instrument was loaded from a venue, and no node with venue
clients was built ([provenance](../provenance.md), [validation](../validation.md)).

> **Warning:** adapters talk to real venues. Loading instruments, building a node
> with venue clients, or running it requires the navigator's explicit
> authorization for that operation, venue, environment (live/testnet/demo), and
> credentials. Default scope is offline config construction.

## What it is

An adapter translates a venue protocol into Nautilus domain objects. Typical
parts: Rust `HttpClient`/`WebSocketClient` ([networking](networking.md)), an
`InstrumentProvider`, a `DataClient`, and an `ExecutionClient`. Official adapters
are implemented in Rust and exposed as Python configs, factories, and types under
`nautilus_trader.adapters.<venue>`. The wheel ships: `aperiodic`, `architect_ax`,
`betfair`, `binance`, `blockchain`, `bybit`, `coinapi`, `coinbase`, `databento`,
`deribit`, `derive`, `dydx`, `finfeed`, `hyperliquid`, `interactive_brokers`,
`kalshi`, `kraken`, `lighter`, `okx`, `polymarket`, `sandbox`, `tardis`.
Capabilities per venue live in the upstream
[integration guides](https://github.com/nautechsystems/nautilus_trader/tree/94490f6e9c61db83253c19a082f45c4ab1079772/docs/integrations);
do not infer one adapter's fields or defaults from another.

## Key semantics (source read)

- **Registration and routing**: factories + configs are registered on
  `LiveNode.builder(...)` under distinct client names; clients are constructed
  when the node is built. Strategies use common APIs (`request_*`, `subscribe_*`,
  `submit_order`) and may pass `client_id`; otherwise venue/default routes apply
  ([routing](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/adapters.md#L49-L58);
  multi-client rules in [live](live.md)).
- **Instruments are not loaded implicitly.** Subscriptions, orders, and
  reconciliation do not load instruments; configure startup loading or request
  and wait until the instrument is in the [cache](cache.md). `load_ids` are
  Nautilus IDs with venue suffix (`BTCUSDT-PERP.BINANCE`), not raw symbols
  ([providers](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/adapters.md#L117-L192)).
- **Execution outcomes are asynchronous.** `OrderSubmitted` means the adapter
  started submission, not venue acceptance; a transport failure can leave the
  outcome unknown, resolved by stream updates, queries, or reconciliation.
- **Reduce-only contract**: an execution client must never silently drop
  `reduce_only=true`; it sends an enforcing venue instruction or rejects before
  transport. The venue can still reject
  ([contract](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/adapters.md#L276-L306)).
- **Bounded history**: a client can declare the lower time limit and completeness
  of historical reports; the engine then avoids applying position economics the
  evidence cannot support.

### Custom adapters (Python)

A separate Python package (optionally backed by its own PyO3 extension) can
subclass the Python client bases and run beside built-in adapters
([custom adapters](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/adapters.md#L60-L115)):

- clients get a **read-only** cache view (`ClientCache`); returned objects are
  snapshots; output is queued typed data/events, so an output call does not mean
  the cache already changed;
- constructors must not start networking or tasks; commands for one client run
  in admission order; a full command queue rejects new work;
- client instances belong to one node run; Redis/PostgreSQL cache backing is
  unsupported with custom clients; v1 Cython adapters must be migrated.

The offline [template](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/examples/live/_template/README.md)
(repository example, not in the wheel) shows data delivery, reconciliation, and
a fill without a venue.

## Python API surface (checked on the wheel; runtime plus `.pyi` stubs)

| API | Signature |
| --- | --- |
| `live.clients.DataClient` / `MarketDataClient` | `(*, name, config, cache: ClientCache, clock, venue=None, instrument_provider=None)` |
| `live.clients.ExecutionClient` | `(*, name, config, cache, clock, trader_id, venue, account_id, account_type, oms_type, base_currency=None, instrument_provider=None, position_reconciliation_tolerance=None)` |
| `live.DataClientConfig` | `(handle_revised_bars=None, instrument_provider=None, routing=None, **_kwargs)` |
| `live.ExecutionClientConfig` | `(instrument_provider=None, routing=None, **_kwargs)` |
| `live.InstrumentProviderConfig` | `(load_all=None, load_ids=None, filters=None, filter_callable=None, log_warnings=None)`; empty config resolved `load_all: false` |
| `live.InstrumentProvider` | `(config: InstrumentProviderConfig \| None = None)` |
| `LiveNodeBuilder.add_data_client` / `add_exec_client` | `(name, factory, config, routing=None)` |
| `LiveNodeBuilder.add_simulated_exec_client` | `(name, factory, config)` |
| `BinanceInstrumentProviderConfig` | `(load_all=True, load_ids=None, filters=None, filter_callable=None, log_warnings=True, query_commission_rates=False)` |
| `load_binance_instruments` | `async (config: BinanceDataClientConfig) -> list[object]` ([source](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/adapters/binance/instruments.py#L25-L34); runs the venue load in a thread) |
| `BinanceEnvironment` | `LIVE`, `TESTNET`, `DEMO` |
| `SandboxExecutionClientConfig` (`nautilus_trader.adapters.sandbox`) | `(venue, starting_balances, account_id=None, base_currency=None, oms_type=None, account_type=None, ..., use_reduce_only=True, ...)` (long; check the stub before use) |
| `Strategy.request_instrument` | `(instrument_id, start=None, end=None, client_id=None, params=None, callback=None)` |
| `Strategy.request_bars` | `(bar_type, start=None, end=None, limit=None, client_id=None, params=None, callback=None)` |
| `Strategy.subscribe_trades` | `(instrument_id, client_id=None, params=None)` |
| `Strategy.subscribe_bars` | `(bar_type, client_id=None, params=None)` |

Note the default difference: generic `InstrumentProviderConfig()` resolved
`load_all=false`, while `BinanceInstrumentProviderConfig` defaults
`load_all=True`. Callbacks and the full request/subscribe catalog: [actors](actors.md),
[strategies](strategies.md).

## Example

Construct a data-client config and register it on a builder without building
or running. Executed on the 2.0.0rc11 wheel.

```python
from nautilus_trader.adapters.binance import (
    BinanceDataClientConfig, BinanceDataClientFactory, BinanceEnvironment,
    BinanceInstrumentProviderConfig, BinanceProductType,
)
from nautilus_trader.common import Environment
from nautilus_trader.live import LiveNode, RoutingConfig
from nautilus_trader.model import TraderId

config = BinanceDataClientConfig(
    product_type=BinanceProductType.USD_M,
    environment=BinanceEnvironment.TESTNET,  # navigator decides; values are placeholders
    instrument_provider=BinanceInstrumentProviderConfig(
        load_all=False, load_ids=["BTCUSDT-PERP.BINANCE"],
    ),
)
builder = LiveNode.builder("CFG-ONLY", TraderId.from_str("TESTER-001"), Environment.SANDBOX)
builder = builder.add_data_client(
    "BINANCE", BinanceDataClientFactory(), config, RoutingConfig(venues=["BINANCE"]),
)
print(type(builder).__name__, config.instrument_provider.load_ids)
# builder.build() / node.run() intentionally not called.
```

Not executed:

- `await load_binance_instruments(config)` (upstream research example): calls the
  venue over the network.
- `builder.build()` with venue clients and `node.run()`: constructs venue clients
  and starts live connectivity.
- The repository template: runs a `LiveNode`; requires the repository checkout and
  the navigator's authorization to run a node.

## Questions for the navigator

- Which venue, product, environment (live/testnet/demo), and account? Which
  credentials source? The driver never chooses or reads credentials.
- Which instruments must be loaded at startup (`load_all` vs `load_ids`), and is
  the adapter's own default acceptable?
- One client per venue or several, and which venue/default routes?
- Built-in adapter or custom package? If custom: Python or PyO3, and which
  NautilusTrader release does it target?
- How are unknown command outcomes and reduce-only rejections handled?

## Pitfalls

- Copying config fields or defaults between adapters.
- Using raw venue symbols in `load_ids`.
- Subscribing or submitting before the instrument is in the cache.
- Treating `OrderSubmitted` as accepted, or a transport error as rejected.
- Mutating `ClientCache` snapshots expecting engine state to change.
- Reusing custom client instances across node runs; Redis/PostgreSQL backing with
  custom clients.
- Building a node with a venue client "just to check construction": factories
  run at build time; keep checks at the config/builder level unless authorized.

## Checklist

- [ ] Venue, environment, account, and credentials source decided by the navigator.
- [ ] Adapter config signature checked against the agreed wheel's stubs.
- [ ] Instrument loading and routing decided; IDs include the venue suffix.
- [ ] Outcome-unknown and reduce-only behavior understood ([live](live.md)).
- [ ] No load/build/run against a venue without explicit authorization.
