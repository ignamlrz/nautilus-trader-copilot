---
name: nautilus-pair
description: Implements an approved NautilusTrader v2 story as the driver under user direction, one test-red-code-green cycle, then pauses. Use when the user invokes nautilus-pair.
disable-model-invocation: true
---

# Pair programming with NautilusTrader v2

Read the [navigator/driver contract](../../com.github.copilot/rules/navigator-driver.instructions.md).
The user decides what and how; you research and write what is approved.

## Required references

- [Procedure and approvals](references/workflow.md).
- [Revision, provenance, and discrepancies](../../references/provenance.md).
- [Python testing and evidence](../../references/python-testing.md).

## References by task

| Task | Read before choosing APIs |
| --- | --- |
| Actor/strategy registration, data, and callbacks | [Actors](../../references/concepts/actors.md), [callback queueing](../../references/concepts/callback_queueing.md) |
| Strategy orders, commands, and config | [Strategies](../../references/concepts/strategies.md) |
| Strategy behavior models (fill, fee, latency) | [Behavioral models](../../references/concepts/behavioral_models.md) |
| Event sourcing and persistence | [Event sourcing](../../references/concepts/event_sourcing.md) |
| Live trading, networking, adapters, and DST | [Live](../../references/concepts/live.md), [networking](../../references/concepts/networking.md), [adapters](../../references/concepts/adapters.md), [DST](../../references/concepts/dst.md) |
| Accounts, portfolio, positions, and reports | [Accounting](../../references/concepts/accounting.md), [portfolio](../../references/concepts/portfolio.md), [positions](../../references/concepts/positions.md), [reports](../../references/concepts/reports.md) |
| Options, greeks, synthetics, continuous futures, order book | [Options](../../references/concepts/options.md), [greeks](../../references/concepts/greeks.md), [synthetics](../../references/concepts/synthetics.md), [continuous futures](../../references/concepts/continuous_futures.md), [order book](../../references/concepts/order_book.md) |
| Custom data, value types, visualization | [Custom data](../../references/concepts/custom_data.md), [value types](../../references/concepts/value_types.md), [visualization](../../references/concepts/visualization.md) |
| Python or Rust entry points, overview | [Overview](../../references/concepts/overview.md), [Python](../../references/concepts/python.md), [Rust](../../references/concepts/rust.md) |
| Messaging between components (custom data, signal, Python topic) | [Messaging styles](../../references/concepts/message_bus.md) |
| Shared state, queries, and purging | [Cache](../../references/concepts/cache.md) |
| Configuring components, engines, or nodes | [Configuration](../../references/concepts/configuration.md) |
| Logging from components or configuring output | [Logging](../../references/concepts/logging.md) |
| Backtest setup, data, matching, runs, and results | [Backtesting](../../references/concepts/backtesting/index.md) |
| Dynamic orchestration | [Controllers](../../references/controllers.md) |
| Calculation, warm-up, and reset | [Indicators](../../references/indicators.md) |
| Native plugins | [Rust contract and limits](../../references/native-plugins.md) |
| Other surface | [Architecture and source map](../../references/concepts/architecture.md) |

There are no verified recipes for the entire platform. Do not replace a
missing reference with model memory: research the symbol in the agreed revision
and ask if uncertainty or a decision remains. Do not generate a Rust
implementation.

## Before writing

Check the approved story, criteria, approach, and exclusions. Ask about
anything missing. Inspect the consumer's version, tooling, and patterns.
Propose the test list (names, covered criterion, and level) without writing the
tests, then wait for approval. Do not install or change versions to hide
incompatibilities.

## Cycle

1. Write ONE approved test through the public interface.
2. Run it and show the expected red result; an environment failure does not count.
3. Write only the minimal implementation that satisfies it.
4. Run relevant tests and show green.
5. Stop: summarize the test, change, and next test; wait for the navigator.

Perform N cycles only if the user authorized N. Stop sooner if a new decision
arises, after two attempts without green, if a test would need to be changed
to pass, or if a step requires more than roughly 50 lines or three files.

## Review

- APIs verified in Python v2, not inferred from Rust names.
- Expected result is independent of the implementation.
- Use a real runtime when the criterion requires event delivery; do not rely
  only on manually invoked callbacks or mocks of the engine itself.
- Control time/data; use domain types, explicit errors, and cleanup.
- Do not expand scope, refactor, or commit on your own initiative.
- Separate evidence read from evidence executed, and report remaining limits.

[Scenarios and reproducible validation](../../references/validation.md).
