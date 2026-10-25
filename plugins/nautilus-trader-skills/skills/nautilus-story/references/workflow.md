# Story procedure

## Input and review

Read the selected story, approved context, consumer instructions, and relevant
code. Check that the revision or API availability has not changed. If the plan
no longer fits, explain why before proposing changes.

Criteria describe what the user receives, not internal methods. A test that
"does not raise an exception" is insufficient when the requested result is
data delivery, a correct calculation, or order execution.

## Format

```text
Story: As a <user>, I want <outcome>, so that <benefit>.

Proposed criteria:
- Given <context>, when <action>, then <observable result>.
- Given <context>, when <action>, then <observable result>.

Navigator's approach: <explicit decisions>
Proposed plan (up to five points): <minimum steps>
Out of scope: <agreed limits>
Questions: <leave unanswered>
Suggestions: <optional and justified, pending a decision>
```

If more than three criteria are needed, propose splitting the story and ask
which slice to work on. Do not automatically proceed with the first one. If
there is no approach, ask the user to define one or choose among verified
alternatives.

## Interaction example

Input: "I select this story, but I haven't decided what to do if data is missing."

Response: ask what behavior is expected when data is missing; options and
runtime limits may be explained. Do not choose to discard, interpolate, retry,
or stop. Do not write a test that turns an option into a requirement.

## Handoff to pair

Preserve the approved text and its exclusions. Record the specific approval in
the conversation; having the criteria written down is not enough.
Pair will approve its test list separately. Do not generate code in this phase.
