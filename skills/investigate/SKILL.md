---
name: do-investigate
description: Use FIRST for any bug report, regression, broken behavior, flaky test, or unexpected production symptom. Enforces Iron Law #2: no fix before investigation. Builds an evidence log, tests up to three hypotheses, and stops before shotgun debugging.
---

# Do Investigate

No fix before investigation. A bug report starts with evidence, not edits.

## Iron Law #2

If the user reports a bug, regression, flaky behavior, failed deploy, or confusing runtime symptom, run this skill before changing code. Do not patch, refactor, or "just try" a fix first.

## Investigation loop

Keep a visible log with four columns:

| Evidence | Hypothesis | Test | Result |
|---|---|---|---|
| <observed fact> | <possible cause> | <smallest verification> | <confirmed / rejected> |

Rules:

1. Gather the smallest reproducible symptom.
2. Trace the data/control flow from symptom backward to source.
3. Form one concrete hypothesis at a time.
4. Run the smallest test that can disprove it.
5. If confirmed, make the minimal fix and add a regression test.
6. If rejected, record why and move to the next hypothesis.

## Three-hypothesis cap

After three rejected fix hypotheses, stop editing. Summarize:

- What was observed
- What was tested
- What was ruled out
- What evidence is still missing
- The next diagnostic you recommend

Then ask the human before continuing. Do not keep poking.

## Freeze scope

During investigation, avoid unrelated edits. If the symptom is localized, use `/do-freeze` or `/do-guard` to lock the work to the affected module.

## Regression requirement

A confirmed bug fix is not complete until there is a regression check:

- Unit test for pure logic
- Integration test for cross-boundary behavior
- E2E test for user-visible flows
- Reproduction script or manual verification only when automation is impossible

## Anti-patterns

- **Don't** fix before reproducing or tracing.
- **Don't** combine multiple hypotheses in one edit.
- **Don't** refactor while fixing.
- **Don't** delete failing tests to get green.
- **Don't** keep editing after three failed hypotheses.

## Handoff

If the root cause remains unclear after the cap, tell the user: *"Investigation reached the three-hypothesis cap. Run `/do-debug-systematic` for the deeper root-cause pass."*
