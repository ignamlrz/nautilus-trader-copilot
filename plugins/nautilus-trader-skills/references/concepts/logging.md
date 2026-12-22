# Logging: component output and runtime configuration

Guide for Python v2 components and engine/node logging configuration. Source:
[logging.md at the reference revision](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/docs/concepts/logging.md),
the [common stubs](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/common/__init__.pyi),
and [config exports](https://github.com/nautechsystems/nautilus_trader/blob/94490f6e9c61db83253c19a082f45c4ab1079772/python/nautilus_trader/config/__init__.pyi).
Evidence is **source read**, plus the `LoggerConfig` fragment below
constructed without error on the `2.0.0rc11` wheel and the `LogLevel` members
listed confirmed there. File output and runtime behavior were not exercised
and no tests were run. See [provenance](../provenance.md)
and [validation](../validation.md).

## Component logging

Actors and strategies use their component logger (for example, `self.log`)
for operational messages. The platform also logs Python and Nautilus
component events. Use the chosen component's public logger rather than
creating a separate global logger without an approved need.

`LogLevel` includes `OFF`, `TRACE`, `DEBUG`, `INFO`, `WARNING`, and `ERROR`.
Choose a level that matches the message; do not use high-volume levels for
every market event by default.

Never put credentials, API keys, secret-bearing config values, or other
sensitive material in log messages. Do not assume config representations
redact secrets; see [configuration](configuration.md).

## Engine and node output

`LoggerConfig` configures stdout/stderr and file output. It can also specify
component-level filters. `FileWriterConfig` describes the file directory,
name, format, and rotation. The config types are exported by
`nautilus_trader.config`; `LogLevel` is exported by
`nautilus_trader.common`.

```python
from nautilus_trader.common import LogLevel
from nautilus_trader.config import FileWriterConfig, LoggerConfig

logging = LoggerConfig(
    stdout_level=LogLevel.INFO,
    fileout_level=LogLevel.DEBUG,
    component_levels={"Portfolio": "INFO"},
    file_config=FileWriterConfig(file_format="json"),
)
```

This fragment only constructs logging settings. Pass them through the
selected `BacktestEngineConfig` or `LiveNodeConfig` field only after checking
that runtime's pinned signature. Do not copy a live configuration into a
backtest or vice versa without verifying the target config.

File logging can prevent startup if the configured path cannot be created or
opened. The logging worker flushes periodically; a sudden process exit can
lose buffered or queued messages. Rotation and retention settings have
specific semantics; use the pinned logging guide before choosing them.

## Callback errors and direct initialization

Python callback exceptions are reported with tracebacks. For the event
callbacks documented upstream, the exception interrupts that invocation but
does not roll back earlier work; the runtime continues dispatching by
default. Callback queue limit failures are different: they end the run and
stop strategies without a market exit (see
[callback delivery](actors.md#callback-delivery-during-a-run)).
`shutdown_on_error` is a separate backtest/live config choice and
must be explicitly decided by the navigator.

Standalone uses of `Logger` require direct logging initialization and keeping
the returned `LogGuard` alive. Engine and node instances manage logging
internally. Do not initialize another process-global logger just to write
from an actor or strategy.

`NAUTILUS_LOG` and Rust `tracing` configuration are outside this Python
component guide. Consult the pinned logging reference and ask before adding
environment-level logging policy.

## Evidence limits

The example is grounded in the pinned documentation and stub exports; it was
constructed on the rc11 wheel but not passed to an engine. The mutable `/latest/` documentation may describe a different
revision. Verify any field, callback behavior, file output, and shutdown
behavior in the consumer project on its selected v2 runtime.

