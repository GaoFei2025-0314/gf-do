---
name: do-review
description: Use after /do-build completes all tasks, before /do-ship. Runs a full-implementation review pass across correctness, security, design, and DX dimensions. Auto-fixes obvious issues, escalates taste decisions, optionally requests cross-model second opinion. Fuses gstack's /review, /cso, /design-review, /codex with Superpowers' severity-tagged code review.
---

# Do Review

Per-task review (Stage A + B during BUILD) catches local issues. This skill catches what only emerges when you look at the whole feature: architectural drift, security holes, design slop, missing docs, drive-by edits.

## Flow

```
digraph do_review {
  "All tasks built" -> "Diff range computed";
  "Diff range computed" -> "Correctness pass";
  "Diff range computed" -> "Security pass (if relevant)";
  "Diff range computed" -> "Design pass (if UI)";
  "Diff range computed" -> "DX pass (if API/CLI/SDK)";
  "Correctness pass" -> "Findings consolidated";
  "Security pass (if relevant)" -> "Findings consolidated";
  "Design pass (if UI)" -> "Findings consolidated";
  "DX pass (if API/CLI/SDK)" -> "Findings consolidated";
  "Findings consolidated" -> "Auto-fix CRITICAL+MAJOR";
  "Auto-fix CRITICAL+MAJOR" -> "Escalate taste decisions";
  "Escalate taste decisions" -> "Cross-model second opinion?";
  "Cross-model second opinion?" -> "Done";
}
```

## Compute the diff range

```bash
git log main..HEAD --oneline
git diff main..HEAD --stat
```

Only review the diff. Don't re-review files that this feature didn't touch.

## Pass 1 — Correctness (always runs)

Severity-tagged findings:

- **CRITICAL**: bug that will hit production, data corruption, race condition, broken contract with callers
- **MAJOR**: incomplete coverage of plan requirements, missing error handling, wrong abstraction
- **MINOR**: code smell, naming, missing comment for non-obvious logic
- **NIT**: style preference

For each finding:
- Location: `file:line`
- What's wrong
- Concrete fix (code snippet)
- Severity

## Pass 2 — Security (if feature handles user input, auth, data, or external services)

OWASP Top 10 + STRIDE checklist. Run only if the feature touches:
- Auth / session / tokens
- User-supplied input → DB / shell / external API
- Permissions / authorization
- Cryptography / secrets
- Network requests to untrusted endpoints

Zero-noise rule: only flag findings at 8/10+ confidence. Every finding must include a **concrete exploit scenario** — "an attacker who can do X could achieve Y because of Z". If you can't write the exploit, the finding is too speculative; drop it.

False-positive exclusions (suppress these unless you have a specific reason):
- `dangerouslySetInnerHTML` with provably-static input
- SQL string concatenation in test files
- Hardcoded test credentials in test files
- Missing CSRF on idempotent GET endpoints

## Pass 3 — Design (if UI surface changed)

Re-rate the four dimensions from `/do-plan` step 3:
- Information hierarchy
- Visual distinctiveness
- Interaction clarity
- Restraint

Take a screenshot of each changed surface using the project's browser or E2E tooling. Compare against the plan's design intent. Flag any dimension that dropped below 7.

AI slop scan:
- Default gradients (purple-to-pink, blue-to-cyan) without earned reason → flag
- Three-column icon grids on landing pages → flag
- Stock-photo hero images → flag
- Border-radius that doesn't vary by element role → flag

## Pass 4 — DX (if API / CLI / SDK / docs changed)

- TTHW (time-to-hello-world): time how long a new user takes to call the new code successfully. Target: under 5 minutes.
- Error messages: do they tell the user what to do, or just what's wrong?
- One magical moment: is there a place this delights, or is it all utilitarian?

## Consolidating findings

Group by severity, then by file. Show the user a single table:

```
CRITICAL (1)
  src/auth.ts:42 — token validation missing exp check
MAJOR (3)
  src/handler.ts:88 — race condition under concurrent writes
  src/api.ts:120 — missing retry on transient errors
  src/types.ts:15 — type assertion hides a bug class
MINOR (5)
  ...
NIT (2)
  ...
```

## Auto-fix policy

- **CRITICAL**: auto-fix and re-run tests. If tests break, revert and escalate.
- **MAJOR**: auto-fix, but show diff to user before committing.
- **MINOR**: auto-fix if trivial (rename, comment), batch-commit with message `chore: review-minor`.
- **NIT**: skip unless user asks.

Every auto-fix produces a separate atomic commit. Never roll fixes into the original task's commit.

## Taste decisions

For findings that are genuinely judgment calls (architecture trade-offs, design preferences), use `ask_user_input_v0` with 2-4 options. One question per decision. Don't batch.

## Cross-model second opinion (optional)

If the feature is critical (auth, payments, data migration, schema changes), offer to run `/do-codex` — a separate model (Codex CLI, or whatever's configured) reviews the same diff independently. Cross-model agreement is a strong signal; disagreement is worth a human look.

## Done condition

`/do-review` is complete when:
- All CRITICAL fixed or explicitly accepted by human
- All MAJOR fixed or explicitly accepted
- Test suite green
- Findings summary written to `docs/do/reviews/YYYY-MM-DD-<feature>.md`

Tell user: *"Review complete. <N> CRITICAL/<M> MAJOR fixed. Ready for `/do-ship`."*

## Anti-patterns

- **Don't** review the whole codebase. Diff range only.
- **Don't** flag NIT findings as MAJOR to look thorough. Severity is calibrated.
- **Don't** auto-fix taste decisions. Escalate them.
- **Don't** invoke `/do-ship` automatically. The human reviews the findings file first.
