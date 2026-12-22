---
name: nautilus-backlog
description: Organizes user requirements into vertical stories for NautilusTrader v2. Use when the user invokes nautilus-backlog; does not refine criteria or generate code.
disable-model-invocation: true
---

# NautilusTrader backlog

The user is the navigator; you are the driver. First read the
[shared contract](../../com.github.copilot/rules/navigator-driver.instructions.md).
Invoking this skill does not authorize the story or pair phases.

## Required reading

- [Architecture and limits](../../references/concepts/architecture.md): Python
  composition and public component boundaries; Rust is runtime context, not
  a default implementation choice.
- [Revision and evidence](../../references/provenance.md): verify v2.
- [Procedure and format](references/workflow.md): output for this phase.
- [Instrument types](../../references/concepts/instruments/index.md) when the
  requested asset, contract, venue, or instrument precision is relevant.

Do not load implementation references unless there is a specific feasibility
question. A Nautilus capability is not a user requirement.

## Before proposing

Ask about anything missing, one specific question at a time:

- Who gets value and what outcome they need.
- Which requirements and exclusions the user has decided.
- Which environment they intend to use: backtest, sandbox, or live; do not
  choose it for them.
- Which v2 revision and Python project they use, if these already exist.
- Which data, instruments, and constraints they have chosen; do not invent
  venues, risk parameters, entry/exit rules, or persistence.

## Procedure

1. Separate confirmed decisions, questions, and proposals. Resolve questions
   with the user before presenting the backlog as ready.
2. Use the architecture to understand the Python-facing system and identify
   questions, not to impose layers or translate internal Rust components into
   story requirements.
3. Propose a small number of vertical slices with observable value. Do not
   create stories per file, actor, indicator, or engine; each story should
   include what is needed end-to-end.
4. Return the format in the reference. Do not include estimates, invented
   priorities, detailed criteria, or code.
5. Wait for the user's approval and selection. Do not open tickets or save
   stories to files unless explicitly asked.

## Review

- Each story can be traced to a user requirement.
- No missing decision has been filled in.
- Relevant v2 limits have been communicated without mixing versions.
- The first proposed story has standalone value; it has not been automatically
  selected for implementation.
- End with an approval question, not by running another skill.

Cases for reviewing behavior: [validation](../../references/validation.md).
