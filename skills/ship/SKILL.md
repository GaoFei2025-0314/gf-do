---
name: do-ship
description: Use after /do-review is clean, to take the feature from "code complete" to "verified in production". Runs verification gate, real-browser QA, coverage audit, PR creation, merge, deploy, and post-deploy canary watch. Fuses gstack's /ship + /qa + /land-and-deploy + /canary with Superpowers' verification-before-completion.
---

# Do Ship

This is the only skill that touches production. It also runs the verification gate that catches everything else.

## Iron Law (re-stated)

**No ship without verification.** Every plan checkbox must be marked done. Every test must be green. The built-in QA verification step must have passed. If any of those is missing, ship aborts.

## Flow

```
digraph do_ship {
  "Review complete" -> "Verification gate";
  "Verification gate" -> "Abort with reason" [label="fail"];
  "Verification gate" -> "QA run" [label="pass"];
  "QA run" -> "QA fixes" [label="bugs found"];
  "QA fixes" -> "QA run";
  "QA run" -> "Coverage audit" [label="clean"];
  "Coverage audit" -> "Bootstrap tests" [label="below threshold"];
  "Bootstrap tests" -> "Coverage audit";
  "Coverage audit" -> "Docs sync" [label="clean"];
  "Docs sync" -> "Sync main";
  "Sync main" -> "Push";
  "Push" -> "Open PR";
  "Open PR" -> "Wait for CI";
  "Wait for CI" -> "Merge";
  "Merge" -> "Deploy";
  "Deploy" -> "Canary watch (15 min)";
  "Canary watch (15 min)" -> "Done";
}
```

## Step 1 — Verification gate

Before anything else, verify:

- [ ] Every task in `docs/do/plans/<plan>.md` has its checkbox marked done (or explicitly skipped with reason)
- [ ] `git status` is clean — no uncommitted work in the worktree
- [ ] Local test suite runs green
- [ ] `docs/do/reviews/<feature>.md` exists and shows no unresolved CRITICAL/MAJOR
- [ ] No `TODO(do)` markers left in changed files

If any gate fails, STOP. Print which gate failed and how to fix it. Do not proceed.

## Step 2 — QA run (real browser, if UI changed)

Launch a real Chromium session. For each user-facing change:

1. Navigate to the affected page
2. Click through the intended flow
3. Test the unhappy paths (empty input, network failure, slow response)
4. Take before/after screenshots
5. For each bug found: write a regression test FIRST, then fix, then commit `qa: <description>`

The QA pass is not done until all flows complete without intervention. Don't paper over bugs. Fix them or remove the feature from this ship.

For non-UI features (CLI, API, library), substitute with an end-to-end integration test that exercises the public surface.

## Step 3 — Coverage audit

Run coverage tool. Compare against project baseline.

- Coverage decreased → flag the uncovered new lines. Add tests or document why they're unreachable.
- No test framework exists → bootstrap one. This is the right time. Pick the framework that matches the stack (Vitest for JS, pytest for Python, etc.) and write the minimum config.
- Project policy says "100% coverage" → enforce strictly.

## Step 4 — Docs sync

Read every doc file the feature touched. For each:
- README — does the new capability appear in the feature list?
- ARCHITECTURE — did we change a structural decision that should be documented?
- CHANGELOG — is there an entry for this feature?
- CLAUDE.md — did we add a new convention or tool the agent should know about?
- API docs — if public API changed, are signatures and examples updated?

Auto-update what drifted. Commit as `docs: sync for <feature>`.

## Step 5 — Push + PR

```bash
git fetch origin main
git rebase origin/main          # cleaner than merge
# resolve conflicts if any — STOP and ask if non-trivial
git push -u origin do/<feature-slug>
gh pr create --fill --base main
```

PR description template (auto-fill from the spec + plan + review):
- **What**: one paragraph from spec
- **Why**: pain from spec
- **Out of scope**: from spec
- **Tests**: `N → M (+K new)`
- **Risk**: from review's CRITICAL/MAJOR findings (now fixed, but document the trickier ones)

## Step 6 — Wait for CI, then merge

Poll the PR's check runs. Don't merge on red.

If CI fails on something local tests didn't catch, that's a discovery worth a `/do-investigate` — not a "rerun until green" loop.

Merge strategy: squash-merge if WIP commits are messy; merge-commit if every task commit is meaningful. Default to squash for Do work because the per-task commits are too granular for `git log` consumers.

## Step 7 — Deploy

If the project has an explicit deploy configuration in `CLAUDE.md` or `docs/do/deploy.md` (deploy command, prod URL, health check endpoint), run it. Otherwise STOP and prompt the user for manual deploy.

Verify deploy succeeded:
- Health check returns 200
- Version endpoint reports the new SHA
- Smoke test against prod (one critical path)

## Step 8 — Canary watch (15 minutes)

After deploy, watch for 15 minutes:
- Error rate (compare against baseline)
- Latency p95 (compare against baseline)
- Console errors on the affected pages
- Any user-reported issues

If anything regresses, ROLL BACK immediately. Don't debug in production. Roll back, then `/do-investigate` in a fresh session.

## Step 9 — Worktree cleanup

```bash
cd <original-repo>
git worktree remove ../<repo>-<feature-slug>
git branch -D do/<feature-slug>          # branch is merged, safe to delete
```

## Done condition

Tell user: *"Shipped. PR #<N> merged, deployed to <env>, canary clean for 15 min. Run `/do-retro` to capture lessons from this sprint."*

Do NOT invoke `/do-retro` automatically — let the user breathe.

## Anti-patterns

- **Don't** ship around a failing test. Fix the test or fix the code.
- **Don't** merge with red CI. Ever.
- **Don't** skip the canary watch. The 15 minutes are cheap insurance.
- **Don't** debug in production. Roll back first, debug in dev.
- **Don't** squash-merge a feature with substantive per-task commits if the team's git log convention preserves them.
