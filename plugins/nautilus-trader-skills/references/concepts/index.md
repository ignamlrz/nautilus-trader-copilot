# Concepts index (NautilusTrader v2.0.0rc11)

Mirror of `docs/concepts` at the pinned revision in
[provenance](../provenance.md). Each page gives the API facts, a short example
where one was run on the wheel, and the source links. Pages marked
"source read" were not executed. Read the page before choosing APIs.

## Architecture and components

- [Overview](overview.md): platform map and value types.
- [Architecture](architecture.md): components and source map.
- [Actors](actors.md): registration, data, timers, and callback delivery.
- [Callback queueing](callback_queueing.md): queue behavior during `run()`.
- [Strategies](strategies.md): strategy configuration and order commands.
- [Behavioral models](behavioral_models.md): fill, fee, and latency models.
- [Event sourcing](event_sourcing.md): the event store (Rust-only).
- [Message bus](message_bus.md): messaging styles.
- [Cache](cache.md): shared state, queries, and purging.
- [Configuration](configuration.md): engines, nodes, and components.
- [Logging](logging.md): component and engine output.

## Backtesting and live

- [Backtesting](backtesting/index.md): setup, data, matching, runs, and results.
- [Live](live.md): live node lifecycle and queue limits.
- [Networking](networking.md): sockets and reconnection.
- [Adapters](adapters.md): adapter configuration and capabilities.
- [DST](dst.md): deterministic simulation (Rust-only).

## Accounting

- [Accounting](accounting.md): accounts, margins, and balances.
- [Portfolio](portfolio.md): portfolio queries.
- [Positions](positions.md): lifecycle, snapshots, and PnL.
- [Reports](reports.md): analysis reports.

## Instruments and derivatives

- [Instruments](instruments/index.md): instrument types.
- [Options](options.md), [greeks](greeks.md), [synthetics](synthetics.md),
  [continuous futures](continuous_futures.md), [order book](order_book.md).

## Data and visualization

- [Custom data](custom_data.md), [value types](value_types.md),
  [visualization](visualization.md).

## Python and Rust

- [Python](python.md): Python entry points and examples.
- [Rust](rust.md): Rust-focused reference (not executed on the wheel).

## Not yet written

`orders/`, `events/`, and `data/` (other than custom data) and `execution/`
are pending in later batches.
