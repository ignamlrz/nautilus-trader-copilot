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
| Actor/strategy registration, data, and callbacks | [Actors and strategies](../../references/actors-strategies.md) |
| Messaging between components (custom data, signal, Python topic) | [Messaging styles](../../references/messaging.md) |
| Shared state, queries, and purging | [Cache](../../references/cache.md) |
| Configuring components, engines, or nodes | [Configuration](../../references/configuration.md) |
| Logging from components or configuring output | [Logging](../../references/logging.md) |
| Backtest setup, data, matching, runs, and results | [Backtesting](../../references/backtesting.md) |
| Dynamic orchestration | [Controllers](../../references/controllers.md) |
| Calculation, warm-up, and reset | [Indicators](../../references/indicators.md) |
| Native plugins | [Rust contract and limits](../../references/native-plugins.md) |
| Other surface | [Architecture and source map](../../references/architecture.md) |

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
