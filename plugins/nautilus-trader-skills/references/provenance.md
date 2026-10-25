# Revision and provenance

## Scope

This library documents **v2 only**, for Python. Research reference:
`224ed24dbc1e98f4779a93592a7c7c8e49fafd85`, `develop` branch, declared version
`2.0.0rc8`. There is no exact tag at that commit.

This separation is documented in
[MIGRATION_V2.md, opening lines](https://github.com/nautechsystems/nautilus_trader/blob/224ed24dbc1e98f4779a93592a7c7c8e49fafd85/MIGRATION_V2.md#L1-L11):
v2 lives in `python/` and `crates/`; the previous distribution is on another
branch. Do not infer the distribution from the common name `nautilus_trader`.
`git describe` finds an ancestor tag; it does not replace the version in
[pyproject.toml](https://github.com/nautechsystems/nautilus_trader/blob/224ed24dbc1e98f4779a93592a7c7c8e49fafd85/python/pyproject.toml#L1-L25).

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

## Previous runtime used for comparison

The available GitHub Actions artifact was built from the previous source
revision `2aae16233e8a9420bfe34f47c95fab548f2be171`, not the current source
revision above and not a `/latest/` resolution. It remains historical execution
evidence; no wheel from the current source revision was installed or tested.

| Dato | Valor |
| --- | --- |
| Run | [40181300948](https://github.com/nautechsystems/nautilus_trader/actions/runs/40181300948) |
| Artifact ID | `12594992969` |
| Wheel | `nautilus_trader-2.0.0rc8.dev20261025+19827-cp314-cp314-manylinux_2_34_x86_64.whl` |
| Version instalada | `2.0.0rc8.dev20261025+19827` |
| Wheel SHA256 | `6366ee3f535205bee233a803619a3cd92801f155103732f61f7dcb46b4c2ed9b` |
| Execution environment | Linux x86_64, CPython 3.14.8 |

The source's declared version and the wheel's dev version differ because of CI
versioning. The artifact API links this artifact to the previous revision's
`head_sha`. Its SHA256 was recorded after download. This **is not cryptographic
attestation verification**: the available `gh` CLI does not support
`attestation`, and the REST attestation request returned 404. Do not claim
Sigstore verification. Actions retention periods can expire.

Keep this runtime separate from the current source revision. Results from this
wheel do not validate the current revision, and not every wheel named
`2.0.0rc8` contains the same code.

## Messaging source

[Messaging](messaging.md) is **source read** only, based on the pinned
`docs/concepts/message_bus.md`, actor bindings, and common stubs. Its
signatures were not introspected on the wheel and no upstream messaging test
was run.

## Cache source

[Cache](cache.md) is **source read** only, based on the pinned
`docs/concepts/cache.md` and common stubs. Its signatures were not
introspected on the wheel and no upstream cache test was run. Known
discrepancy: docs describe cache `add`/`get` with bytes; the stub uses
`Sequence[int]`/`list[int]`.

## Configuration source

[Configuration](configuration.md) is **source read** only, based on the
pinned `docs/concepts/configuration.md` and Python stubs. Its signatures were
not introspected on the wheel and no upstream test was run.

## Logging source

[Logging](logging.md) is **source read** only, based on the pinned
`docs/concepts/logging.md` and Python stubs. Its signatures were not
introspected on the wheel and no upstream test was run.

## Backtesting source

[Backtesting](backtesting.md) is **source read** only, based on the pinned
`docs/concepts/backtesting/` pages and `backtest/__init__.pyi`. Relevant
upstream test paths were identified as research pointers, but not inspected
or run for this reference; backtest signatures were not introspected on the
wheel.

## Architecture source

[Architecture](architecture.md) summarizes selected sections of the pinned
`docs/concepts/architecture.md`, `overview.md`, `python.md`, and `rust.md`.
The current web pages are mutable secondary sources and do not replace those
pinned documents.

## Instrument source

[Instrument types](instruments/README.md) indexes the pinned
`docs/concepts/instruments/index.md` and 19 type-specific references. The local
research checkout was verified at the pinned commit. All 19 pinned type pages
were read; the references summarize documented fields, class-specific
semantics, examples, and adapter mentions. Python signatures were not
introspected, examples were not executed, and no instrument tests were run.

Official website references are mutable and supplemental; they do not override
the pinned revision.

## Official website references

- [Home](https://nautilustrader.io/docs/latest/).
- [Actores](https://nautilustrader.io/docs/latest/concepts/actors/).
- [Message Bus](https://nautilustrader.io/docs/latest/concepts/message_bus/).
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

## Discrepancies and cautions

- The comment in the
  [actor fixture](https://github.com/nautechsystems/nautilus_trader/blob/224ed24dbc1e98f4779a93592a7c7c8e49fafd85/python/tests/unit/common/actor.py#L15-L20)
  about not defining `__init__` is not a universal rule. The
  [binding](https://github.com/nautechsystems/nautilus_trader/blob/224ed24dbc1e98f4779a93592a7c7c8e49fafd85/crates/common/src/python/actor.rs#L1348-L1391)
  implements it; the documentation allows custom initializers.
- `handle_quote_tick` is a Python indicator API in this revision; do not rename
  it because strategies use `on_quote`. See [indicators](indicators.md).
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
