---
name: do-build
description: Use after /do-plan has produced an approved plan at docs/do/plans/. Implements the plan task-by-task using a fresh subagent per task, enforcing TDD (RED-GREEN-REFACTOR) and two-stage review (spec compliance + code quality). This is the critical fusion of Superpowers' subagent-driven-development and TDD with gstack's worktree-per-feature parallelism.
---

# Do Build

This skill is where the Iron Laws live. There is no "build mode" in gstack — it falls back to default Claude. Do replaces that with Superpowers' rigor.

## Iron Laws (re-stated, because this is where they get violated)

1. **No production code before its test was watched failing.** If you wrote code first, delete it. Start the task over. No "I'll just adapt this scaffold" exceptions.
2. **One task at a time.** Subagent finishes task N completely (RED → GREEN → REFACTOR → 2-stage review → mark done) before task N+1 starts.
3. **Context isolation.** Each subagent receives only the task text + the minimum context needed. Not the whole plan, not the conversation history.

## Flow

```
digraph do_build {
  "Plan loaded" -> "Worktree created";
  "Worktree created" -> "Baseline tests green?";
  "Baseline tests green?" -> "Fix baseline first" [label="no"];
  "Baseline tests green?" -> "Extract task N" [label="yes"];
  "Extract task N" -> "Dispatch implementer subagent";
  "Dispatch implementer subagent" -> "Subagent has questions?";
  "Subagent has questions?" -> "Answer, redispatch" [label="yes"];
  "Subagent has questions?" -> "Spec compliance reviewer" [label="no"];
  "Spec compliance reviewer" -> "Compliant?";
  "Compliant?" -> "Send back to implementer" [label="no"];
  "Compliant?" -> "Code quality reviewer" [label="yes"];
  "Code quality reviewer" -> "Critical issues?";
  "Critical issues?" -> "Send back to implementer" [label="yes"];
  "Critical issues?" -> "Mark task done" [label="no"];
  "Mark task done" -> "More tasks?";
  "More tasks?" -> "Extract task N" [label="yes"];
  "More tasks?" -> "Final review" [label="no"];
  "Final review" -> "/do-review";
}
```

## Step 0 — Worktree

Before any task, create a git worktree for this feature:

```bash
git worktree add ../<repo>-<feature-slug> -b do/<feature-slug>
cd ../<repo>-<feature-slug>
<project setup commands from CLAUDE.md>
<run test baseline>
```

If baseline tests are not green, STOP. Fix the baseline before adding new work. New work on a red baseline is malpractice.

## Step 1 — Load the plan, create TodoWrite

Read `docs/do/plans/<plan>.md` ONCE. Extract every task with full text and context. Create a TodoWrite with one item per task.

Never re-read the plan during execution. The TodoWrite is the source of truth.

## Step 2 — Per-task subagent dispatch

For each task in order:

**Dispatch the implementer.** Send a fresh subagent (general-purpose Task) with:
- The full text of THIS task only (RED + GREEN + REFACTOR sections)
- One paragraph of context about what other tasks have produced so far
- The relevant file paths
- Instruction to follow `do-tdd` (the TDD sub-skill, see below)

The implementer subagent must:
1. Write the failing test (RED).
2. Run it. Watch it fail with the expected error message.
3. Write minimal code (GREEN).
4. Run all tests. Confirm green.
5. Refactor only if needed. Confirm still green.
6. Commit with message `<task-id>: <task-name>`.

If the implementer asks questions, answer with the minimum context needed and redispatch. Don't dump the whole plan back at it.

## Step 3 — Two-stage review (per task)

After the implementer reports done:

**Stage A — Spec compliance.** Dispatch a fresh subagent. Give it ONLY:
- The task text from the plan
- The git diff for this task

Question: "Does this diff implement the task as specified? Anything missing? Anything extra?"

If non-compliant → send back to implementer with the gap.

**Stage B — Code quality.** Dispatch a fresh subagent. Give it:
- The git diff
- The project's style/architecture conventions (CLAUDE.md excerpts)

Severity-tagged findings:
- **CRITICAL**: bug, security issue, data loss risk → must fix
- **MAJOR**: missing test, wrong abstraction, will hurt next task → must fix
- **MINOR**: naming, comment, small improvement → fix if quick
- **NIT**: style preference → skip unless trivial

Critical/major issues → send back to implementer.

## Step 4 — Iron Law verification

Before marking the task done, verify:

- [ ] Test was written first (check commit order or implementer's report)
- [ ] Test was watched failing with the expected error (not just any error)
- [ ] Minimal code was written — nothing beyond what the test requires
- [ ] All tests still green
- [ ] One task = one cycle. No extra refactoring of unrelated code.

If any box is unchecked, the task is not done. The implementer either fixes it or you redispatch.

## Step 5 — TodoWrite marking

Mark the task complete in TodoWrite immediately. Do not batch mark at the end. If a task turned out to be unnecessary (e.g., previous task covered it), mark it skipped with a one-line reason.

## Step 6 — When all tasks done

Tell the user: *"Build complete. <N> tasks shipped across <M> commits. Run `/do-review` for the full-implementation review pass."*

Do NOT invoke `/do-review` automatically.

## When TDD makes you angry

You will be tempted to skip TDD. The rationalizations:

- *"It's a one-line change."* → One-line test. Two minutes.
- *"The test is obvious."* → Then writing it is trivial.
- *"I already wrote it without a test."* → Delete it. Start over. The Iron Law is non-negotiable.
- *"There's no clean way to test this."* → That's a design signal. The code is too coupled. Use dependency injection. Simplify the interface.

If you find yourself arguing with the Iron Law, stop. Ask the human partner. They might override (CLAUDE.md says no TDD on this project, fine). But you don't override on your own.

## Subagent context budget

Each subagent gets:
- ~2K tokens of task text
- ~500 tokens of plan context (what previous tasks built, file structure)
- File contents read fresh by the subagent (NOT pre-loaded)

This is the point. The subagent's context window is fresh per task. That's why context drift doesn't happen.

## When subagents are unavailable

If the harness doesn't support subagents (Gemini CLI, some Codex configs), fall back to sequential execution in the main session. Take a `git commit` checkpoint after every task. Read the next task fresh from the plan file rather than from memory.

## Anti-patterns

- **Don't** load the whole plan into the implementer's context. Send the task only.
- **Don't** let the implementer write multiple tasks at once.
- **Don't** skip Stage B because Stage A passed. Both are required.
- **Don't** commit without running tests. Tests run before every commit, always.
- **Don't** refactor adjacent code during a task. That's a separate plan.
