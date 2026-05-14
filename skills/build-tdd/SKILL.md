---
name: do-build-tdd
description: Use inside /do-build for each implementation task. Enforces RED/GREEN/REFACTOR: write the test first, watch it fail for the expected reason, write minimal production code, verify green, then refactor.
---

# Do Build TDD

Production code requires a test that failed first.

## RED — write the failing test

Before production code:

1. Identify the smallest behavior the task needs.
2. Write the test that proves that behavior.
3. Run only the relevant test first.
4. Confirm it fails for the expected reason.

If it passes immediately, the test did not prove new behavior. Fix the test or reconsider the task.

## GREEN — minimal implementation

Write only enough production code to pass the failing test.

Rules:

- No broad refactor.
- No speculative abstraction.
- No unrelated cleanup.
- No extra features not demanded by the test.

Run the relevant test, then the project-appropriate broader suite.

## REFACTOR — improve with safety

Only refactor after green:

1. Improve names, structure, or duplication if it helps now.
2. Keep behavior unchanged.
3. Run tests again.
4. Stop when the code is clear enough.

## Done condition

This sub-skill is complete when the task has a test that failed for the expected reason, minimal implementation passes it, relevant tests are green, and refactoring (if any) stayed green.

## Verification checklist

Before task completion:

- [ ] Test was written before production code.
- [ ] Failure was observed and matched the expected reason.
- [ ] Implementation is minimal.
- [ ] Edge/error cases at the boundary are covered.
- [ ] All relevant tests pass with clean output.
- [ ] Mocks are used only where real dependencies are impractical.

## If code already exists

If production code was written before the failing test, delete or revert it before continuing. Do not preserve it and write a test afterward.

## Anti-patterns

- **Don't** write implementation first.
- **Don't** treat type errors as the RED phase.
- **Don't** assert implementation details when behavior is what matters.
- **Don't** leave tests broad, flaky, or timing-dependent.
- **Don't** skip tests because the change is small.
