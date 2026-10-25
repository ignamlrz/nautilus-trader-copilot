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
complete API coverage. [Architecture](references/architecture.md) guides
backlog/story; pair consults testing, actors/strategies, controllers,
indicators, and native plugin limits. No agents or separate technical skills
are included.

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

Official documentation supports `copilot plugin install ./plugin` and
subdirectory packages such as `OWNER/REPO:plugin`. This library has not been
persistently installed or published. To distribute it, keep this entire
directory, including references, the rule, and notices; copying only one skill
breaks its links. Check rule loading with your version and installed path;
installation alone is not considered sufficient in the tested CLI.

The library's own license still needs to be decided before publication. See
[third-party notices](THIRD_PARTY_NOTICES.md).

## Revision and dependencies

Source: commit `2aae16233e8a9420bfe34f47c95fab548f2be171`, declared version
`2.0.0rc8`; compared against a dev wheel built from that commit.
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
- [CLI reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-plugin-reference).
- [Skills in the CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills).
