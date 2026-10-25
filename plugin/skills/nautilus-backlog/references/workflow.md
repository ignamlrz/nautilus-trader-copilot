# Backlog procedure

## Conversation

1. Listen to the idea and list what has been explicitly decided.
2. Ask about one uncertainty at a time. You may suggest an answer, but do not
   adopt it.
3. If no stack has been specified, ask about Python and the v2 revision. Do not
   choose the architecture.
4. Ask about costly decisions only when relevant: multiple users, permissions,
   currencies, persistence, replay, or connectivity. Do not add requirements.
5. Propose a short backlog (as a guideline, no more than 10–15 stories).

Use real business actors: a researcher, operator, or another role identified by
the user. A story actor is not automatically a `DataActor`. Do not invent a
graphical interface to shape a trading story.

## Output format

```text
Context: <objective and user>
Confirmed stack and revision: <provided/verified details>
Confirmed decisions: <approved decisions only>

1. As a <user>, I want <outcome>, so that <benefit>.
2. As a <user>, I want <outcome>, so that <benefit>. Requires: #1

Open questions: <questions, not assumed answers>
```

Include `Requires` only when there is a real dependency. The order shown does
not imply an approved priority. Do not include estimates or detailed design.

## Interaction example

Input: "I want to evaluate my strategies with historical data."

Correct response: ask what outcome the researcher wants and what data/strategy
they have chosen. Do not invent an instrument, period, commissions, or metrics.
After receiving answers, propose stories grounded in them.

Counterexample: "I'll create Binance, an EMA strategy, Redis, and a dashboard."
That invents requirements and architecture; it is not an acceptable backlog.

## Handoff

Request approval. Work on story only after the user selects a story. If they
ask to save it, confirm the destination if they have not specified one. Do not
interpret an example in this reference as a consumer requirement.
