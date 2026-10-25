# Revision and provenance

## Scope

This library documents **v2 only**, for Python. Research reference:
`2aae16233e8a9420bfe34f47c95fab548f2be171`, `develop` branch, declared version
`2.0.0rc8`. There is no exact tag at that commit.

This separation is documented in
[MIGRATION_V2.md, opening lines](https://github.com/nautechsystems/nautilus_trader/blob/2aae16233e8a9420bfe34f47c95fab548f2be171/MIGRATION_V2.md#L1-L11):
v2 lives in `python/` and `crates/`; the previous distribution is on another
branch. Do not infer the distribution from the common name `nautilus_trader`.
`git describe` finds an ancestor tag; it does not replace the version in
[pyproject.toml](https://github.com/nautechsystems/nautilus_trader/blob/2aae16233e8a9420bfe34f47c95fab548f2be171/python/pyproject.toml#L1-L25).

## Evidence and levels

Each reference distinguishes:

- **Source read**: inspected binding/export, documentation, or test.
- **Signature executed**: introspection of the Python surface of the specified wheel.
- **Test executed**: specific selection and result in [validation](validation.md).
- **Not checked**: scenarios, platforms, or integrations that were not run.

An existing signature does not demonstrate complete behavior. A cited test is
not an executed test. A Rust test alone does not demonstrate the Python interface.

## Runtime used for comparison

GitHub Actions artifact from the same commit, not a `/latest/` resolution:

| Dato | Valor |
| --- | --- |
| Run | [40181300948](https://github.com/nautechsystems/nautilus_trader/actions/runs/40181300948) |
| Artifact ID | `12594992969` |
| Wheel | `nautilus_trader-2.0.0rc8.dev20261025+19827-cp314-cp314-manylinux_2_34_x86_64.whl` |
| Version instalada | `2.0.0rc8.dev20261025+19827` |
| Wheel SHA256 | `6366ee3f535205bee233a803619a3cd92801f155103732f61f7dcb46b4c2ed9b` |
| Execution environment | Linux x86_64, CPython 3.14.8 |

The source's declared version and the wheel's dev version differ because of CI
versioning. The artifact API links this artifact to the reference `head_sha`.
Its SHA256 was recorded after download. This **is not cryptographic
attestation verification**: the available `gh` CLI does not support
`attestation`, and the REST attestation request returned 404. Do not claim
Sigstore verification. Actions retention periods can expire.

The references keep the source revision and this runtime separate. Do not
claim that every wheel named `2.0.0rc8` contains the same code.

## Mutable documentation

Web consulted: **2026-10-25**.

- [Home](https://nautilustrader.io/docs/latest/).
- [Actores](https://nautilustrader.io/docs/latest/concepts/actors/).
- [Testing](https://nautilustrader.io/docs/latest/developer_guide/testing/).
- [Plugins nativos](https://nautilustrader.io/docs/latest/developer_guide/plugins/).

In the reviewed excerpts, the website and local documentation match. The
entire website was not checked. The references point mainly to commit-pinned
URLs; `/latest/` is supplemental, never an immutable reference.

## Discrepancies and cautions

- The comment in the
  [actor fixture](https://github.com/nautechsystems/nautilus_trader/blob/2aae16233e8a9420bfe34f47c95fab548f2be171/python/tests/unit/common/actor.py#L15-L20)
  about not defining `__init__` is not a universal rule. The
  [binding](https://github.com/nautechsystems/nautilus_trader/blob/2aae16233e8a9420bfe34f47c95fab548f2be171/crates/common/src/python/actor.rs#L1348-L1391)
  implements it; the documentation allows custom initializers.
- `handle_quote_tick` is a Python indicator API in this revision; do not rename
  it because strategies use `on_quote`. See [indicators](indicators.md).
- The `PluginConfig` test checks configuration, not native plugin host
  availability. See [native limits](native-plugins.md).
- Copilot CLI 1.0.103 discovers the skills with `--plugin-dir`, but
  `instruction list` does not display the packaged rule by itself. Explicit
  loading through `COPILOT_CUSTOM_INSTRUCTIONS_DIRS` was verified. See
  [installation](../README.md). Do not assume automatic loading.

## Collaboration method

Adapted from **hola-ai**, Nicolas Schurmann, MIT:
revision `8601ef546e91893256c2dea0be61584fcf991fad`.

- [README](https://github.com/nschurmann/hola-ai/blob/8601ef546e91893256c2dea0be61584fcf991fad/README.md).
- [Backlog](https://github.com/nschurmann/hola-ai/blob/8601ef546e91893256c2dea0be61584fcf991fad/skills/backlog/SKILL.md).
- [Story](https://github.com/nschurmann/hola-ai/blob/8601ef546e91893256c2dea0be61584fcf991fad/skills/story/SKILL.md).
- [Pair](https://github.com/nschurmann/hola-ai/blob/8601ef546e91893256c2dea0be61584fcf991fad/skills/pair/SKILL.md).

The [MIT notice](../THIRD_PARTY_NOTICES.md) is retained.
The adaptations are v2 references, Python/Rust separation, evidence, and
Copilot loading validation; they do not authorize the AI to make navigator
decisions.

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
