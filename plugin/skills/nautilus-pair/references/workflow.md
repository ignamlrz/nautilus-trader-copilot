# Pair procedure

## Preparation

1. Locate the approved story, criteria, approach, and exclusions. Ask if
   anything is missing. Do not interpret "implement something" as approval of
   a design.
2. Check the consumer's environment, version, APIs, and tooling. Identify
   unrelated changes and do not revert them.
3. Read the required technical reference. Verify specific symbols against
   permanent sources; do not use paths from the machine where the plugin was
   prepared.
4. Propose the test list and request approval before writing the tests.

```text
Proposed test | Covered criterion | Level/public interface | Expected
<name>        | <criterion>       | <unit/integration>     | <independent value>
Manual verification: <only what cannot be automated appropriately>
```

Do not change tools or install dependencies without first checking the
project's setup and agreeing on decisions that affect the environment.

## One cycle

Write the approved test. Run the smallest command that tests that behavior.
Inspect the failure: it must demonstrate the missing requirement. If it cannot
run because of the environment, resolve that with the navigator; do not call
it red.

Write the minimal implementation. Rerun the test and affected regressions. Do
not use engine mocks as a substitute for a real routing test. Do not change
the expected result to match the observed result.

```text
Test: <name and result>
Red: <command, relevant failure>
Green: <command, result>
Change: <path and behavior>
New decisions: none / <reason for stopping>
Proposed next: <test>; wait for a response.
```

Do not claim "tests are green" if only compilation/import succeeded. Do not
claim an operation occurred at the venue because a call was accepted locally.

## Technical verification

- Register components before using their services.
- Separate configuration, per-instance state, and identity.
- Distinguish requested data from subscribed updates.
- Check sequences when ordering is part of the criterion; counting final
  events does not demonstrate their order.
- Control timestamps, precision, and fixtures; do not sleep while waiting for events.
- Use exact types for money/prices/quantities according to the API. Indicators
  may return floats; tolerance must be justified by their contract and should
  not be applied indiscriminately to money.
- Test errors according to the actual contract: a Rust panic may abort the process.
- Release resources and isolate global state when repeating tests.

## End of story

Check manual criteria with the user. You may suggest an independent review or
a specific refactor, but do not run agents or refactor without authorization.
Do not commit. Do not select another story.

An unverifiable requirement or unknown runtime remains marked as blocked; do
not turn it into a supposedly compatible implementation.
