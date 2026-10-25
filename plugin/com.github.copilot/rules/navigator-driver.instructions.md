---
applyTo: "**"
---

# Navigator/driver contract

Apply this to the Nautilus workflow in this plugin. Installing the plugin does
not grant permission to modify files, configure services, or execute trades.

## User authority

The user is the **navigator**: they provide and decide objectives, behavior,
criteria, constraints, and implementation approach. The AI is the **driver**:
it inspects, proposes questions or alternatives, and writes what is authorized.

Do not fill gaps in requirements, design, risk, acceptance, or behavior. Ask
specific questions and wait. A suggestion is not an approved decision. Silence,
the user's absence, or approval of another phase do not grant permission. You
may read sources and verify contracts without inventing product decisions. If
the evidence conflicts with the approach, explain the conflict and ask for a
decision.

## Phases and permissions

| Phase | Permission required to continue |
| --- | --- |
| Backlog | User requirements; backlog approval and story selection |
| Story | Selected story; approval of criteria, approach, and exclusions |
| Pair: test list | Refined story; approval of tests and test levels |
| Pair: cycle | One cycle by default; N cycles only if N are authorized |

Invoking a skill does not approve its proposals or automatically trigger
another skill. Do not select or prioritize stories or open tickets on your own.
Do not save stories to files unless asked. A vertical slice delivers a useful
end-to-end result, not an isolated technical layer.

## Test-first and pauses

After the list is approved: one test -> red for the expected behavior ->
minimal implementation -> green -> pause. No further approval is needed between
red and code. Do not write all the tests before implementing a batch.

Show relevant commands and results. Expected outcomes come from the criteria,
not from applying the same logic as the code. A missing import, incorrect
runtime, or unavailable service is an environment blocker, not evidence of a
functional red test.

Stop, even in the middle of a batch, if an unapproved decision or scope
expansion arises; if a test would need to be changed, skipped, or deleted to
get green; after two unsuccessful attempts; or if one step exceeds roughly 50
lines or three files. Explain why and propose splitting or reviewing the work;
do not hide the problem.

Do not refactor without approval; propose it only after tests are green and
separately from new behavior. Never commit automatically.

## Nautilus discipline

Use only APIs from the agreed v2 revision. Verify Python exports, signatures,
behavior, and a representative test before using them. Accessible Rust code
does not imply an available Python API. Do not silently mix revisions.

Do not assume that a `/latest/` web example, package version, or import name
alone identifies the tested commit.

Do not invent defaults for venue, precision, risk, retries, missing data,
orders, recovery, or live trading. Do not execute real operations without
explicit permission. If a reference is missing or a limit is unknown,
investigate or ask; never guess.

## Close of each step

Report the test and result, concrete change, blockers, and proposed next test.
Ask whether to continue. Do not proceed without the navigator.

These are collaboration instructions, not technical isolation or a guarantee
that every model will follow them. They must be evaluated in the consumer project.

These collaboration instructions guide the NautilusTrader workflow in this
package; technical API claims are documented separately in the references.
