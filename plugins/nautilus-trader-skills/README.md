# NautilusTrader skills

Three process skills for **Python with NautilusTrader v2**:

```text
/nautilus-backlog -> /nautilus-story -> /nautilus-pair
    requirements      story             test -> red -> code -> green -> pause
```

You are the navigator: you decide what and how. The AI asks about gaps, proposes
alternatives, and writes what you approve. It does not choose stories or continue
without permission. The test list is approved before tests are written; after
that, one cycle is the default, not a complete unattended implementation.

The references provide bounded, verifiable knowledge, not a guarantee of
complete API coverage. [Architecture](references/concepts/architecture.md) guides
backlog/story, which also consult the
[instrument index](references/concepts/instruments/index.md) when relevant; pair
consults testing, actors/strategies, messaging, cache, configuration, logging,
backtesting, instrument types, controllers, indicators, and native plugin
limits. The `nautilus-assistant` agent routes questions and workflows to these
skills and answers from a table of all bundled references.

## Load without global installation

In a POSIX shell, replace the value with the **full plugin directory**:

```bash
PLUGIN_DIR="/path/to/plugin"
export COPILOT_CUSTOM_INSTRUCTIONS_DIRS="$PLUGIN_DIR/com.github.copilot/rules"
copilot --plugin-dir "$PLUGIN_DIR"
```

If you already have `COPILOT_CUSTOM_INSTRUCTIONS_DIRS`, preserve your existing
directories using the format supported by your CLI; do not overwrite them
without reviewing them. In PowerShell, set the same variable with
`$env:COPILOT_CUSTOM_INSTRUCTIONS_DIRS` and pass the directory with `--plugin-dir`.

**Compatibility checked with CLI 1.0.103:** `--plugin-dir` discovers the skills,
but `instruction list` does not show the rule merely because it is packaged.
The variable above loads it explicitly. Mentioning it in the README alone is
not enough. All three skills also link to the same rule rather than duplicating it.

Before use:

```bash
copilot --plugin-dir "$PLUGIN_DIR" skill list --json
copilot --plugin-dir "$PLUGIN_DIR" instruction list --json
```

Check that all three skills and `navigator-driver.instructions.md` appear.
Invoke the skills explicitly in a session. The frontmatter requests
`disable-model-invocation: true`; **the absence of automatic activation has not
yet been tested in a conversational session**. Loading and instructions are
not a security mechanism and do not replace reviewing actions.

## Installation and distribution

Use the **`nautilus-trader-copilot` marketplace** to install
**`nautilus-trader-skills`**. The following requires the repository-root
`.github/plugin/marketplace.json` and this package directory,
`plugins/nautilus-trader-skills/`, to be published on the default branch of
`ignamlrz/nautilus-trader-copilot`:

```bash
copilot plugin marketplace add ignamlrz/nautilus-trader-copilot
copilot plugin install nautilus-trader-skills@nautilus-trader-copilot
copilot plugin list
```

The first command registers the catalog; the second installs the plugin.
The marketplace entry's `source` is `./plugins/nautilus-trader-skills`,
relative to the repository root, not to the marketplace manifest.

Keep this entire directory, including references, the rule, and notices;
copying only one skill breaks its links. Check rule loading with your version
and installed path; installation alone is not sufficient in the observed CLI.
For an installed plugin, `copilot skill list --json` reports skill paths:
go up from `skills/nautilus-backlog` to find the plugin root, then follow the
[explicit rule setup](#load-without-global-installation) using that directory.
Preserve other configured instruction directories. Start a new Copilot session
in your consumer project and invoke the three skills explicitly.

### Migrate from a direct installation

Direct repository installs are deprecated. If you previously installed from
`ignamlrz/nautilus-trader-copilot:plugin`, register the published marketplace
as above and check availability **before uninstalling anything**:

```bash
copilot plugin marketplace browse nautilus-trader-copilot
```

If it was already registered, refresh it first with
`copilot plugin marketplace update nautilus-trader-copilot`.
Keep the current installation if the catalog cannot be loaded or the plugin
is not listed. Once it is available, replace only the old direct installation:

```bash
copilot plugin uninstall nautilus-trader-skills
copilot plugin install nautilus-trader-skills@nautilus-trader-copilot
copilot plugin list
```

Changing the update command alone does not migrate the installation source.
Recheck skill paths and any explicit rule-directory setting after migration.
Local `--plugin-dir` loading above remains a development option; it is not
the deprecated persistent direct-install workflow.

### Update a marketplace installation

```bash
copilot plugin marketplace update nautilus-trader-copilot
copilot plugin update nautilus-trader-skills@nautilus-trader-copilot
copilot plugin list
```

Refresh the catalog first, then update the installed plugin. Neither command
publishes your local changes. Maintainers must keep `version` in `plugin.json`
and the repository-root marketplace entry synchronized and publish both
manifests along with changed plugin files on the default branch.

After installation, migration, or updating, start a new session or use
`/restart`. Refresh any explicit `COPILOT_CUSTOM_INSTRUCTIONS_DIRS` path
if the installed directory changed, preserving other configured directories,
and confirm the rule with `copilot instruction list --json`.

The library's own license still needs to be decided before publication. See
[third-party notices](THIRD_PARTY_NOTICES.md).

## Revision and dependencies

Source: release tag `v2.0.0rc11`, commit
`94490f6e9c61db83253c19a082f45c4ab1079772`, declared version `2.0.0rc11`.
Execution evidence uses the PyPI wheel `nautilus_trader==2.0.0rc11`
(CPython 3.14, Linux x86_64) with a recorded SHA256.
[Provenance, SHA256, and discrepancies](references/provenance.md).

The skills do not require the `nautilus_trader/` checkout. Linked official
examples and tests are research sources. To generate/run code, you need your
Python project and a v2 runtime with known provenance. Do not simply install
whatever stable version the package index resolves without checking it.

## Testing references, not test infrastructure

The package contains instructions and references. It does not include a test
suite, an upstream reproducer, or testing dependencies.

[Review criteria and evidence limits](references/validation.md).
The cited official tests explain how Nautilus tests its components. The TDD
cycle applies when the user invokes pair in their project, not when installing
or reading these skills. Newly generated strategies have not been validated.

To expand or update the package, follow the
[update procedure](references/provenance.md#updating); do not mix in another
revision simply because a `/latest/` URL points to it.

## Format sources

- [Copilot plugins](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/plugins-creating).
- [Plugin marketplaces](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/plugins-marketplace).
- [CLI reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-plugin-reference).
- [Skills in the CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills).
