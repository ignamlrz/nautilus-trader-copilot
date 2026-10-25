# NautilusTrader Skills

A library of **three process skills** for developing with NautilusTrader v2:
backlog, story, and pair. The user is the navigator; the AI implements as the
driver, with approvals and test-first cycles.

- [Using and loading the plugin](plugin/README.md).
- [Navigator/driver rule](plugin/com.github.copilot/rules/navigator-driver.instructions.md).
- [Reference map](plugin/references/architecture.md).
- [Revision and evidence](plugin/references/provenance.md).
- [Review criteria and evidence limits](plugin/references/validation.md).

The distributable package is `plugin/`. `nautilus_trader/` is a local research
source, not a consumer dependency, and is not modified by this library. No
agents, other skills, or Rust implementations are included.

## Install from GitHub

Once this repository is available at
[`ignamlrz/nautilus-trader-copilot`](https://github.com/ignamlrz/nautilus-trader-copilot),
install the plugin from any project:

```bash
copilot plugin install ignamlrz/nautilus-trader-copilot:plugin
copilot plugin list
```

The `:plugin` suffix selects the directory containing `plugin.json`; the
repository root is not the plugin root. No marketplace registration is required.
Start a new Copilot session in the project where you want to use the skills.
Invoke `/nautilus-backlog`, `/nautilus-story`, or `/nautilus-pair` explicitly.

**Shared rule loading:** with CLI 1.0.103, do not assume installing the plugin
automatically loads the navigator/driver rule. Follow the
[explicit rule-loading instructions](plugin/README.md#load-without-global-installation).
For an installed plugin, use its installed directory, not this repository's
local directory. `copilot skill list --json` reports each skill's `path`; for
`nautilus-backlog`, go up from `skills/nautilus-backlog` to the plugin root.
Check `copilot instruction list --json` for `navigator-driver.instructions.md`.

## Use the plugin inside Copilot CLI

After installation and shared rule setup, open a terminal in your **consumer
project**, not in this skills repository:

```bash
cd /path/to/your/nautilus-project
copilot
```

Inside the interactive Copilot session, check the available customizations:

```text
/plugin list
/skills list
/instructions
```

Look for `nautilus-trader-skills`, its three skills, and the navigator/driver
rule. If a skill is missing or disabled, inspect it through `/skills`; after
installing or updating, restart the session before continuing.

The following examples are **prompts to enter in Copilot**, not shell commands.
Work interactively: you approve each phase, rather than asking for the whole
backlog to be implemented unattended.

### 1. Describe your idea with backlog

```text
Use /nautilus-backlog. I want to develop a NautilusTrader v2 project.
Here is my goal and the requirements I have decided: <your requirements>.
Ask me about missing information; do not choose requirements or architecture for me.
```

Provide your environment, Nautilus revision, data choices, and constraints when
asked. Review the proposed vertical stories, adjust them, and explicitly approve
the backlog. This phase should not write code.

### 2. Select and refine one story

```text
Use /nautilus-story for this story: <paste the story you selected>.
Here is how I want to implement it: <your approach and constraints>.
Propose acceptance criteria and a short plan. Ask about gaps and wait for approval.
```

Review the criteria, implementation approach, and exclusions. Approve them
explicitly before moving to pair. If you start a new session, paste the approved
story and decisions instead of assuming Copilot remembers them.

### 3. Implement with pair

```text
Use /nautilus-pair for the story, criteria, and approach approved above.
First propose the test list and wait for my approval. Do not write code yet.
```

After reviewing the proposed list, you can reply:

```text
I approve this test list. Do one test -> red -> minimum implementation -> green
cycle, then stop so I can review the change.
```

Review the result before authorizing the next cycle. To authorize a batch,
state the number of cycles explicitly. New design decisions still require a
pause and your approval.

Pair consults the bundled Nautilus references as needed; you do not need to
invoke separate actor or strategy skills. Tests and implementation belong to
the consumer project and its approved story. Installing this plugin does not
install NautilusTrader, start trading, or authorize changes by itself.

## Update after publishing changes

As the maintainer, push the changed plugin files to the repository's default
branch. Bump `version` in `plugin/plugin.json` when publishing a new plugin
version, for example from `0.1.0` to `0.1.1`.

On each machine where the plugin is installed, run:

```bash
copilot plugin update nautilus-trader-skills
copilot plugin list
```

`nautilus-trader-skills` is the plugin's `name` in `plugin/plugin.json`, not the
GitHub repository name. This fetches the published update from the installation
source; it does not publish your local edits. Do not rely on automatic updates
for a directly installed plugin.

Start a new Copilot session, or use `/restart` in an existing session, to load
the updated content. If you configured an explicit installed rule directory,
check that it still resolves after the update and refresh it if necessary.

To update every installed plugin instead:

```bash
copilot plugin update --all
```

Command formats are documented in the
[official Copilot CLI plugin reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-plugin-reference#cli-commands).

## Scope

This deliverable contains skills and references, not strategy code or test
infrastructure. The TDD instructions describe how pair should work when the
skills are used in a consumer project.
It has not been published or installed globally, and no license has been chosen.
