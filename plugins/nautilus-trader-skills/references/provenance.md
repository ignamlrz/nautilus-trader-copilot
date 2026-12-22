# Revision and provenance

## Scope

This library documents **v2 only**, for Python. Research reference: release
tag [`v2.0.0rc11`](https://github.com/nautechsystems/nautilus_trader/releases/tag/v2.0.0rc11)
(GitHub-signed, released 14 December 2026), commit
`94490f6e9c61db83253c19a082f45c4ab1079772`, declared version `2.0.0rc11`.
The local `nautilus_trader/` submodule is checked out at that commit. The
previous reference was `224ed24dbc1e98f4779a93592a7c7c8e49fafd85` (`develop`,
`2.0.0rc8`), an ancestor of the tag; its claims were re-reviewed against the
rc11 diff and are not carried over without that review.

This separation is documented in
[MIGRATION_V2.md, opening lines](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/MIGRATION_V2.md#L1-L11):
v2 lives in `python/` and `crates/`; the previous distribution is on another
branch. Do not infer the distribution from the common name `nautilus_trader`.
A tag or package name alone does not identify the tested code; the tag commit
and the version declared in
[pyproject.toml](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/pyproject.toml#L1-L26)
were both checked.

## Evidence and levels

Each reference distinguishes:

- **Source read**: inspected binding/export, documentation, or test.
- **Signature executed**: introspection of the Python surface of the specified wheel.
- **Test executed**: specific selection and result in [validation](validation.md).
- **Not checked**: scenarios, platforms, or integrations that were not run.

An existing signature does not demonstrate complete behavior. A cited test is
not an executed test. A Rust test alone does not demonstrate the Python interface.

## User-facing documentation and internal research

- If a user asks for official documentation without specifying the repository
  source or code, provide the official NautilusTrader website URL.
- For precise internal research into v2 fields, constructors, or behavior, read
  the Markdown documentation in the repository at the pinned revision above.
- Keep both links in relevant references. Website `/latest/` pages are mutable
  and user-facing; repository Markdown URLs pinned to the revision support
  version-specific technical claims.

## Runtime used for execution evidence

Execution evidence comes from the official PyPI wheel for the same release,
installed into a disposable virtual environment outside this repository.

| Field | Value |
| --- | --- |
| Source | [PyPI `nautilus_trader` 2.0.0rc11](https://pypi.org/project/nautilus-trader/2.0.0rc11/) |
| Wheel | `nautilus_trader-2.0.0rc11-cp314-cp314-manylinux_2_34_x86_64.whl` |
| Installed version | `2.0.0rc11` |
| Wheel SHA256 | `571368d02352b406775e87baf0d42f95e5c516c330ba1e0ecbd2cee104923325` |
| Uploaded | 2026-12-14T03:16:26Z; `requires_python` `>=3.13,<3.16` |
| Execution environment | Linux x86_64, CPython 3.14.10 |

The local SHA256 matches the digest published by PyPI. PyPI also serves a
publish attestation whose statement subject has the same digest and whose
publisher is GitHub `nautechsystems/nautilus_trader`, workflow `build.yml`,
environment `release`. That attestation was **read, not cryptographically
verified**; do not claim Sigstore verification. The wheel's version matches
the tag's declared version, but no reproducible build linked the wheel bytes
to the commit.

The previous execution evidence used a CI artifact built from
`2aae16233e8a9420bfe34f47c95fab548f2be171` (`2.0.0rc8.dev20261025+19827`). It
is superseded and does not validate rc11. Other wheels, platforms, or Python
versions were not tested.

## Messaging source

[Messaging](concepts/message_bus.md) is **source read**, based on the pinned
`docs/concepts/message_bus.md`, `docs/concepts/callback_queueing.md` (new in
rc11), actor bindings, and common stubs. Its decision-table signatures were
introspected on the rc11 wheel and the two signal-order tests were run; custom
data and Python topic delivery were not executed.

## Cache source

[Cache](concepts/cache.md) is **source read**, based on the pinned
`docs/concepts/cache.md`, `callback_queueing.md`, and common stubs. Its query
signatures were introspected on the rc11 wheel and one `add`/`get` probe was
run (returned `bytes`); no upstream cache test was run. Known discrepancy: the
stub still declares `Sequence[int]`/`list[int]`.

## Configuration source

[Configuration](concepts/configuration.md) is **source read**, based on the pinned
`docs/concepts/configuration.md` and Python stubs. Core exports were confirmed
importable on the rc11 wheel; other fields and defaults were not introspected
and no upstream test was run.

## Logging source

[Logging](concepts/logging.md) is **source read**, based on the pinned
`docs/concepts/logging.md` and Python stubs. Its example was constructed on
the rc11 wheel; runtime output was not exercised and no upstream test was run.

## Backtesting source

[Backtesting](concepts/backtesting/index.md) is **source read**, based on the pinned
`docs/concepts/backtesting/` pages and `backtest/__init__.pyi`. Relevant
upstream test paths were identified as research pointers, but not inspected
or run for this reference; only the `BacktestEngine` methods listed in
[Python testing](python-testing.md) were introspected on the wheel.

## Architecture source

[Architecture](concepts/architecture.md) summarizes selected sections of the pinned
`docs/concepts/architecture.md`, `overview.md`, `python.md`, `rust.md`, and
`callback_queueing.md`. The current web pages are mutable secondary sources
and do not replace those pinned documents.

## Instrument source

[Instrument types](concepts/instruments/index.md) indexes the pinned
`docs/concepts/instruments/index.md` and 19 type-specific references. The local
research submodule was verified at the pinned commit. Between rc8 and rc11
only the `crypto_option.md` and `option_contract.md` pages changed; those two
references were updated, their constructors introspected, and their examples
executed on the rc11 wheel. For the other 17, Python signatures were not
introspected, examples were not executed, and no instrument tests were run.

Official website references are mutable and supplemental; they do not override
the pinned revision.

## Official website references

- [Home](https://nautilustrader.io/docs/latest/).
- [Actores](https://nautilustrader.io/docs/latest/concepts/actors/).
- [Message Bus](https://nautilustrader.io/docs/latest/concepts/message_bus/).
- [Callback Queueing](https://nautilustrader.io/docs/latest/concepts/callback_queueing/).
- [Cache](https://nautilustrader.io/docs/latest/concepts/cache/).
- [Configuración](https://nautilustrader.io/docs/latest/concepts/configuration/).
- [Logging](https://nautilustrader.io/docs/latest/concepts/logging/).
- [Backtesting](https://nautilustrader.io/docs/latest/concepts/backtesting/).
- [Architecture](https://nautilustrader.io/docs/latest/concepts/architecture/).
- [Overview](https://nautilustrader.io/docs/latest/concepts/overview/).
- [Python](https://nautilustrader.io/docs/latest/concepts/python/).
- [Rust](https://nautilustrader.io/docs/latest/concepts/rust/).
- [Instruments](https://nautilustrader.io/docs/latest/concepts/instruments/).
- [Testing](https://nautilustrader.io/docs/latest/developer_guide/testing/).
- [Plugins nativos](https://nautilustrader.io/docs/latest/developer_guide/plugins/).

The website is mutable and was not revalidated against the current source
revision. The references point mainly to commit-pinned URLs; `/latest/` is
supplemental, never an immutable reference.

## Concept pages source

Batch 1 covers the new pages under `concepts/`, all pinned to the rc11 commit.
Examples were run on the rc11 wheel unless marked otherwise:

- Executed: [actors](concepts/actors.md) signatures,
  [accounting](concepts/accounting.md), [portfolio](concepts/portfolio.md),
  [positions](concepts/positions.md), [reports](concepts/reports.md),
  [strategies](concepts/strategies.md), [event sourcing](concepts/event_sourcing.md)
  (Rust-only, not executed on the wheel), [options](concepts/options.md),
  [greeks](concepts/greeks.md), [order book](concepts/order_book.md),
  [custom data](concepts/custom_data.md), [value types](concepts/value_types.md),
  [python](concepts/python.md) offline examples.
- Source read only: [callback queueing](concepts/callback_queueing.md)
  scenarios, [behavioral models](concepts/behavioral_models.md) detail,
  [networking](concepts/networking.md), [adapters](concepts/adapters.md) lists,
  [DST](concepts/dst.md) (Rust-only), [Rust](concepts/rust.md), and the
  `run_async` example in [python](concepts/python.md).
- Plotting examples in [visualization](concepts/visualization.md) were not run;
  matplotlib and plotly are not in the validation environment.

Discrepancies found while reviewing these pages are recorded in the page where
they apply, for example order book naming and `DataType` identity in
[order book](concepts/order_book.md) and [custom data](concepts/custom_data.md).

## Discrepancies and cautions

- The comment in the
  [actor fixture](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/tests/unit/common/actor.py#L15-L20)
  about not defining `__init__` is not a universal rule. The
  [binding](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/crates/common/src/python/actor.rs#L1083-L1124)
  implements it; the documentation allows custom initializers.
- `handle_quote_tick` is a Python indicator API in this revision; do not rename
  it because strategies use `on_quote`. The strategy/actor registration method,
  however, was renamed in rc11 to `register_indicator_for_quotes`. See
  [indicators](indicators.md).
- rc11 removed the `xfail` from the signal-order tests: queued delivery inside
  a run now passes them, but synchronous delivery outside a run can still
  reenter. See [actors/strategies](concepts/actors.md).
- rc11 replaced `OptionContract.currency` with strike/quote/settlement
  currencies. See [OptionContract](concepts/instruments/option_contract.md).
- The `PluginConfig` test checks configuration, not native plugin host
  availability. See [native limits](native-plugins.md).
- Copilot CLI 1.0.103 discovers the skills with `--plugin-dir`, but
  `instruction list` does not display the packaged rule by itself. Explicit
  loading through `COPILOT_CUSTOM_INSTRUCTIONS_DIRS` was verified. See
  [installation](../README.md). Do not assume automatic loading.

## Consumer and maintenance dependencies

Consumer: the complete plugin, Copilot CLI, Python project, and verified v2
runtime. Use the project's test runner. It does not need the clone used to
prepare the references, upstream `tests.*`, or absolute paths from this machine.

Maintenance: a checkout of the revision may be consulted to compare bindings
and run official tests. Those tests have their own dependencies; they are not
automatically reusable in a consumer project that only has a wheel.

## Updating

1. Explicitly choose the new revision with the user.
2. Compare linked symbols and tests, Python exports, and documentation.
3. Record discrepancies before adopting a different API.
4. Verify the new artifact's provenance; rerun affected cases in a consumer
   project and the loading and collaboration tests.
5. Publish new results, limits, and plugin version. Do not retain a
   compatibility claim based only on the previous version.
