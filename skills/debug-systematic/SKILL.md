---
name: do-debug-systematic
description: Use after /do-investigate reaches the three-hypothesis cap or when a bug has no obvious hypothesis. Runs a four-phase root-cause process: investigation, pattern analysis, hypothesis testing, implementation.
---

# Do Debug Systematic

This is the fallback when quick investigation runs out of signal. Slow down and complete each phase before moving on.

## Phase 1 — Investigation

Collect facts without changing code:

- Exact symptom and reproduction steps
- Expected vs actual behavior
- Relevant logs, screenshots, traces, failing tests, or user reports
- Recent changes touching the path
- Code/data flow from input to failure
- Boundaries crossed: UI, API, database, filesystem, network, auth, cache

Write a short timeline of where the value or control flow changes.

## Phase 2 — Pattern analysis

Look for shape, not fixes:

- Does the failure happen for all inputs or one class of inputs?
- Is it deterministic, timing-sensitive, environment-specific, or data-specific?
- Does a nearby feature work through the same path?
- Is the failing behavior a missing guard, stale state, race, wrong boundary, wrong assumption, or contract mismatch?

Summarize the pattern in one sentence.

## Phase 3 — Hypothesis and testing

Create one root-cause hypothesis:

```text
Because <cause>, when <condition>, <system> does <wrong behavior> instead of <expected behavior>.
```

Then test it with the smallest possible check. Prefer a failing automated test. If automation is impossible, use a minimal reproduction command or manual verification with captured evidence.

Do not implement until the hypothesis explains the observed pattern.

## Phase 4 — Implementation

Fix one root cause:

1. Write or preserve the failing reproduction.
2. Make the smallest code change that addresses the cause.
3. Run the reproduction and relevant tests.
4. Check for sibling paths with the same root cause.
5. Document what was fixed and what was ruled out.

## Anti-patterns

- **Don't** bundle refactors with the fix.
- **Don't** patch symptoms while the cause is unknown.
- **Don't** skip reproduction because the fix feels obvious.
- **Don't** test multiple hypotheses with one edit.
- **Don't** continue after evidence contradicts the hypothesis; revise it.

## Completion

Tell the user: *"Root cause identified: <cause>. Fix verified by <test/reproduction>."* If the root cause is still unknown, say exactly what evidence is missing.
