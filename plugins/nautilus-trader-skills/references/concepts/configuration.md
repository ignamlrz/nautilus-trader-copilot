# Configuration: typed settings and defaults

Guide for choosing and composing Python v2 configuration objects. Source:
[configuration.md at the reference revision](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/configuration.md),
with public exports in the
[config package](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/config/__init__.pyi).
Evidence is **source read**; on the `2.0.0rc11` wheel, the core exports named
below were confirmed importable from `nautilus_trader.config` and an unknown
keyword to `BacktestEngineConfig` raised `TypeError`. Other fields and
defaults were not introspected and no upstream tests were run. See
[provenance](../provenance.md) and [validation](../validation.md).

## Choose the owning config

NautilusTrader uses typed config objects for data clients, execution clients,
engines, and strategies. Higher-level configs compose component settings.
Start from the runtime the navigator chose:

| Need | Configuration direction |
| --- | --- |
| Backtest | `BacktestEngineConfig` and the selected engine/client configs |
| Live node | `LiveNodeConfig` and separate adapter data/execution configs where applicable |
| Python actor/strategy | `DataActorConfig` / `StrategyConfig` and the user-defined fields approved for the component |
| Adapter-specific behavior | Import that adapter's config from its public adapter module and consult its pinned docs |

Core config types are exported from `nautilus_trader.config`; adapter configs
are exported from their adapter modules. Follow the selected node or engine's
documented construction path; creating a config object does not by itself
register or start a component. Exact fields and construction sequence are
outside this summary; verify them for the selected component and revision.

## Defaults are field- and type-specific

- A Python parameter default of `None` does not tell you whether the resolved
  config stores `None`, applies a Rust default, disables a feature, or defers
  to the environment. Read the field documentation.
- Do not assume an omitted value and explicit `None` mean the same thing
  without checking the exact field.
- `Type::default()` and `Type::builder().build()` can differ. Use the
  construction path documented for that config; do not transfer defaults
  between types or versions.
- A displayed default is not a recommendation for a particular strategy,
  venue, or risk policy. Ask the navigator when a setting changes behavior.

## Validate config inputs

- Fixed Python config constructors can reject unknown keywords with
  `TypeError`; extensible `DataActorConfig`, `StrategyConfig`, and
  `ExecutionAlgorithmConfig` accept extra fields for Python subclasses.
  Do not infer one constructor's behavior from another.
- Mutability is type-specific. Many wrappers expose read-only properties;
  use setters only where the exact config documents them.
- Rust deserialization rules and Python constructor binding are separate.
  Do not assume `deny_unknown_fields` in one path means the other has the
  same behavior.
- Configs can hold credentials. Do not print or log a config, repr, or
  serialized form until the exact secret-redaction behavior is verified.
  Keep credentials out of examples and generated source.

## Scope and evidence

This is a Python-facing guide, not a Rust implementation guide. A Rust config
builder example in upstream docs does not establish a public Python API.
Adapter fields and defaults are adapter-specific; see the exact pinned
integration guide rather than copying values from another venue. This file
does not certify any constructor signature at runtime. Verify the selected
config with the consumer's pinned v2 wheel before coding against it.
