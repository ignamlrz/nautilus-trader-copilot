# Native plugins: limits of this Python deliverable

**These are not the Copilot plugins that package these skills.**
Nautilus defines Rust `cdylib` artifacts with a C-ABI boundary.
This reference does not authorize generating Rust or promise an executable host.

## Known contract

The [local guide](https://github.com/nautechsystems/nautilus_trader/blob/224ed24dbc1e98f4779a93592a7c7c8e49fafd85/docs/developer_guide/plugins.md)
and the [consulted website](https://nautilustrader.io/docs/latest/developer_guide/plugins/)
agree: `nautilus-plugin` defines artifact identity and primitives, not
loading/registration/execution. The loading host belongs to an internal
deployment outside the repository. The ABI is alpha and unstable: pin
compatible versions.

The manifest validates ABI version, build schema, strings, and precision.
Boundary structures must follow the C contract; do not extrapolate it to
Python objects or a stable Rust ABI.

## What the sources actually test

| Source | Checks | Does not demonstrate |
| --- | --- | --- |
| [manifest.rs:295-430](https://github.com/nautechsystems/nautilus_trader/blob/224ed24dbc1e98f4779a93592a7c7c8e49fafd85/crates/plugin/src/manifest.rs#L295-L430) | Validation and rejection of incompatible ABI, schema, strings, or precision | End-to-end loading and execution |
| [test_live_configs.py:107-129](https://github.com/nautechsystems/nautilus_trader/blob/224ed24dbc1e98f4779a93592a7c7c8e49fafd85/python/tests/unit/live/test_live_configs.py#L107-L129) | Readback of `PluginConfig(path, type_name, config, sha256)` | Library existence, effective verification of that hash, or host availability |

The public config is imported from `nautilus_trader.live`. Do not reuse the
example path `target/debug/...` as though it exists in a consumer project.
Do not use the test's all-zero hash as a real hash.

## Pair workflow

If a story depends on a native plugin, ask what artifact and host the user has,
which version/precision they use, and which part they intend to integrate from
Python. Explain the available evidence before promising an implementation.

Without a verifiable host, record an integration blocker. Do not replace it
with a mock and claim the plugin works. Expanding to Rust requires another
explicit decision from the navigator.

The Rust tests cited here were read, not run. Running the Python config test
does not change that limit. See [validation](validation.md).
