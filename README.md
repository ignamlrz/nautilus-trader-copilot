# NautilusTrader Copilot Skills

Reusable GitHub Copilot CLI skills for planning and implementing **Python
projects with NautilusTrader v2**. The package guides a human-led workflow:
define requirements, refine one story, then implement it in small, reviewed
test-first cycles.

## Skills

| Skill | Purpose |
| --- | --- |
| `/nautilus-backlog` | Turn user-defined goals and requirements into small, vertical stories. |
| `/nautilus-story` | Refine one selected story into approved criteria and an implementation approach. |
| `/nautilus-pair` | Implement the approved story through user-approved test-first cycles. |

The skills share a navigator/driver rule and consult version-pinned technical
references for NautilusTrader APIs, implementation details, and evidence.

## Install

After the marketplace manifest and
`plugins/nautilus-trader-skills/` package are available on the default branch of
[`ignamlrz/nautilus-trader-copilot`](https://github.com/ignamlrz/nautilus-trader-copilot),
register the marketplace and install the plugin:

```bash
copilot plugin marketplace add ignamlrz/nautilus-trader-copilot
copilot plugin install nautilus-trader-skills@nautilus-trader-copilot
copilot plugin list
```

The first command registers the catalog; the second installs the plugin.
The marketplace entry points to `./plugins/nautilus-trader-skills`, relative to
the repository root.

Direct repository installs are deprecated. If you already installed from
`ignamlrz/nautilus-trader-copilot:plugin`, first register the marketplace and
confirm the plugin is listed:

```bash
copilot plugin marketplace add ignamlrz/nautilus-trader-copilot
copilot plugin marketplace browse nautilus-trader-copilot
```

If it is already registered, refresh it with
`copilot plugin marketplace update nautilus-trader-copilot`. Keep the current
installation if the marketplace is unavailable or does not list the plugin.
After confirming availability, replace the direct installation:

```bash
copilot plugin uninstall nautilus-trader-skills
copilot plugin install nautilus-trader-skills@nautilus-trader-copilot
copilot plugin list
```

These uninstall instructions apply only to the prior direct installation.
After migration, recheck the installed skill paths and any explicit rule path.

## Use in Copilot CLI

Open Copilot CLI in the NautilusTrader project where you want to use the skills:

```bash
cd /path/to/your/nautilus-project
copilot
```

In the interactive session, verify that the plugin and customizations are
available:

```text
/plugin list
/skills list
/instructions
```

Then invoke the skills in order:

1. **Plan the backlog.** Describe your objective and known requirements. Review
   the proposed stories and approve the backlog; this step should not write code.
2. **Refine one story.** Select a story, provide your implementation approach
   and constraints, then review and approve its criteria and plan.
3. **Pair on implementation.** Ask for a proposed test list and approve it.
   Proceed one test -> red -> minimal implementation -> green cycle at a time,
   then review before authorizing another cycle.

For example, start with:

```text
Use /nautilus-backlog for my NautilusTrader v2 project.
Here are my goal and confirmed requirements: <your requirements>.
Ask about missing information; do not choose requirements or architecture for me.
```

The user remains responsible for requirements, design decisions, and approvals.
Installing the plugin does not install NautilusTrader or authorize changes,
service configuration, or trading activity.

### Shared rule loading

With Copilot CLI 1.0.103, plugin installation exposed the skills, but did not
automatically show the packaged navigator/driver rule. Follow the
[rule-loading instructions](plugins/nautilus-trader-skills/README.md#load-without-global-installation)
and use the installed plugin path. `copilot skill list --json` reports skill
paths; go up from `skills/nautilus-backlog` to find the plugin root. Check
`copilot instruction list --json` to confirm the rule is loaded. Preserve any
other configured instruction directories.

## Update

After publishing changes to the default branch, keep the version in
`plugins/nautilus-trader-skills/plugin.json` and the plugin entry in
`.github/plugin/marketplace.json` synchronized. Then refresh the catalog and
update the installed plugin:

```bash
copilot plugin marketplace update nautilus-trader-copilot
copilot plugin update nautilus-trader-skills@nautilus-trader-copilot
copilot plugin list
```

Refreshing the catalog does not install an update; updating the plugin does not
publish local changes. Start a new Copilot session or use `/restart` after an
update. If you configured an explicit rule directory, check its installed path
and refresh it if needed.

## Technical basis

This package documents NautilusTrader v2 only. Its API references are tied to
the source revision, implementation, examples, and tests recorded in
[provenance and revision notes](plugins/nautilus-trader-skills/references/provenance.md).
The local
`nautilus_trader/` checkout is research material; it is not required in projects
that use the plugin and is not modified by it.

## Scope and license

The package contains three process skills, instructions, and technical
references. It does not include trading strategies, NautilusTrader itself, or
test infrastructure. Its license has not yet been selected; review the
[package notices](plugins/nautilus-trader-skills/THIRD_PARTY_NOTICES.md) before
redistribution.
