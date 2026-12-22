---
name: nautilus-story
description: Refines a user-selected NautilusTrader v2 story with approved criteria and approach. Use when the user invokes nautilus-story; never writes code.
disable-model-invocation: true
---

# Refine a story

Read the [navigator/driver contract](../../com.github.copilot/rules/navigator-driver.instructions.md).
Work only on the story selected by the user. Do not select the next one.

## Required reading

- [Architecture](../../references/concepts/architecture.md).
- [Revision and evidence](../../references/provenance.md).
- [Procedure and format](references/workflow.md).
- [Instrument types](../../references/concepts/instruments/index.md) when the
  selected story depends on a particular instrument or its constraints.

Consult the technical reference listed in the architecture map only when a
capability or limit affects the criteria or approach. Do not load the entire catalog.
Use the architecture's Python-facing component boundaries to understand the
approved behavior; Rust internals are not default acceptance criteria or an
implementation choice. Ask before assuming a native Rust change is required.

## Preliminary questions

- What is the story, and which context/requirements were approved?
- Which observable result and edge cases does the user want to accept?
- How do they want it implemented, and which design constraints have they decided?
- Which revision and data does the consumer project have?

If an answer is missing, ask and wait. Do not turn your suggestions into
acceptance criteria. Research may rule out an incompatible API, but it does not
authorize choosing an alternative behavior.

## Procedure

1. Read the story, consumer instructions, and relevant code.
2. Propose 2–3 Given/When/Then criteria, focused exclusively on behavior.
3. If more are needed, propose splitting the story; wait for a selection.
4. Reflect the user's stated approach in a plan of up to five points. If none
   was stated, present options and ask them to decide.
5. Make exclusions and questions explicit. Check capabilities against v2.
6. Request approval of the criteria and approach. Do not write tests or code.

## Review

- One story only; do not create a new backlog unless asked.
- Criteria are verifiable and do not prescribe incidental details.
- No trading rules or architecture have been invented.
- Every relevant limit is visible and referenced.
- The handoff to pair contains actual approval, not assumed approval.

[Conversational validation](../../references/validation.md).
