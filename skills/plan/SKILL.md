---
name: do-plan
description: Use after a spec exists (docs/do/specs/...) and before any code is written. Runs CEO + engineering + design review on the spec, then decomposes it into 2-5 minute TDD-shaped tasks. Fuses gstack's /autoplan multi-dimensional review with Superpowers' writing-plans atomic decomposition.
---

# Do Plan

A plan is not a TODO list. A plan is a contract between phases: every task is small enough to fit in one context window, has an exact file path, and produces verifiable output.

## Flow

```
digraph do_plan {
  "Spec loaded" -> "CEO review";
  "CEO review" -> "Eng review";
  "Eng review" -> "Design review (if UI)";
  "Design review (if UI)" -> "Task decomposition";
  "Eng review" -> "Task decomposition" [label="no UI"];
  "Task decomposition" -> "Plan document written";
  "Plan document written" -> "Human approval";
}
```

## Step 1 — CEO review (taste / scope)

Read the spec. Ask one question:

> Is this the **10-star version** of the wedge? Or is there an even narrower wedge inside the wedge?

Run one of four modes:

- **EXPANSION** — wedge is too narrow, misses the point. Suggest scope additions.
- **SELECTIVE EXPANSION** — keep wedge, add 1 high-leverage extra.
- **HOLD SCOPE** — spec is right-sized. Move on.
- **REDUCTION** — wedge is still too big. Cut.

Surface only the decision, not the analysis. The human picks one. Default to HOLD SCOPE unless you have a strong reason.

## Step 2 — Engineering review (architecture / risk)

Write three sections inline:

**Data flow**: ASCII diagram. Where data enters, where it lives, where it goes.

```
[user input] → [validator] → [domain logic] → [storage]
                    ↓               ↓
                [error]         [event bus]
```

**Failure modes**: List the 3-5 most likely ways this breaks in production. For each: detection method, recovery path.

**Test matrix**: What needs to be tested at unit / integration / e2e level. The PLAN owns this — BUILD just executes it.

## Step 3 — Design review (only if UI)

For every UI surface in the spec, rate 0-10 across four dimensions:

- **Information hierarchy** (does the eye land where it should?)
- **Visual distinctiveness** (does this look like a product or like "AI generated"?)
- **Interaction clarity** (can someone use this without instructions?)
- **Restraint** (have we removed everything that doesn't earn its space?)

For any dimension below 7, explain what a 10 looks like and edit the spec to get there. Use `ask_user_input_v0` for taste decisions — one question per choice.

**AI slop detection**: flag default gradients, generic icon grids, dashboard clichés, AI-stock-photo vibe. The fix is almost always "remove and substitute one bolder typographic decision."

For non-UI projects (CLI, API, SDK), substitute this step with **DX review**: TTHW (time to "hello world"), error message clarity, one magical moment.

## Step 4 — Task decomposition (Superpowers discipline)

Write the plan to `docs/do/plans/YYYY-MM-DD-<slug>.md`. Structure:

```markdown
# <Feature Name> Implementation Plan

> Required sub-skills: `do-build` will dispatch this task-by-task using subagents and TDD.

## Files touched

- `src/foo/bar.ts` — new, owns X behavior
- `src/foo/bar.test.ts` — new, tests X
- `src/baz.ts` — modified, calls X

(One responsibility per file. If a file has two responsibilities, split it.)

## Tasks

### Task 1: <verb-phrase, 2-5 minutes>

**Context**: <one sentence — what this task knows that future tasks won't>

**RED** (write failing test):
- File: `src/foo/bar.test.ts`
- [ ] Test name: `<exact name>`
- [ ] Assertion: `<exact assertion in prose>`
- [ ] Run test, verify it fails with `<expected error>`

**GREEN** (minimal implementation):
- File: `src/foo/bar.ts`
- [ ] Implement `<exact function signature>`
- [ ] Run test, verify it passes
- [ ] All other tests still green

**REFACTOR** (cleanup):
- [ ] Extract `<helper>` if needed
- [ ] Verify still green

**Done when**: test passes, no other tests broken, file under 200 lines.

### Task 2: ...
```

## Atomic task discipline

Every task must:
- Take 2-5 minutes for a subagent to complete
- Touch at most 2 files
- Have exactly one RED → GREEN → REFACTOR cycle
- Be implementable without reading any other task

If a task is bigger, split it. If it's smaller, merge it with the next one.

## When to break into multiple plans

If the spec touches genuinely independent subsystems (auth + billing + onboarding), write three separate plans. Each plan should produce working, testable software on its own.

## Human approval gate

After writing the plan, show the user the file list and task count. Get explicit approval before any code is written. Example:

> *Plan written: 11 tasks across 4 files. Estimated 35-55 min in subagent mode. Approve to proceed to `/do-build`?*

## Anti-patterns

- **Don't** generate a plan from your head. Read the spec file first.
- **Don't** pad tasks. 11 small tasks > 4 big ones.
- **Don't** mix RED/GREEN/REFACTOR across tasks. Each task owns one cycle.
- **Don't** include "research" or "investigate" as tasks. Those happen before the plan, not in it.
- **Don't** invoke `/do-build` automatically. The user approves the plan first.
