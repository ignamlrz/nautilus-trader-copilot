# Library maintenance

Read and follow the [navigator/driver contract](plugins/nautilus-trader-skills/com.github.copilot/rules/navigator-driver.instructions.md).
The user decides scope and approach; do not fill in missing decisions.

- Keep only the three process skills unless authorized to expand them.
- Document NautilusTrader v2 exclusively and preserve the revision and evidence.
- Do not modify `nautilus_trader/`: it is a local research source.
- Do not copy contracts between skills; use relative references within the plugin.
- Create skills and references, not test suites, reproducers, or testing environments.
- Testing references guide future pair work in a consumer project.
- Do not attribute to a static test what requires running a consumer project.
- Do not commit or publish unless requested.

Before changing a documented API, consult
[provenance](plugins/nautilus-trader-skills/references/provenance.md) and
[validation](plugins/nautilus-trader-skills/references/validation.md).
