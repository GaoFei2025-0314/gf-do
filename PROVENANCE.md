# gf-do — Provenance Map

Every Do skill is built from specific elements of gstack and/or Superpowers. This document maps them so you can audit the fusion and update Do when upstream changes.

> Note on naming: this doc uses "Do" as the methodology shorthand. The project name is gf-do; skill names carry the `do-` prefix (e.g., `do-spec`). Provenance is the same either way.

## Per-skill provenance

### `using-do`

| Element | Source |
|---|---|
| Skill routing flowchart | Superpowers `using-superpowers/SKILL.md` |
| Iron Laws concept (numbered, non-overridable) | Superpowers TDD + gstack `/investigate` "Iron Law: no fixes without investigation" |
| User > Iron Laws > Skills > Default hierarchy | Superpowers `using-superpowers` |
| Announce skill use in one line | Superpowers convention |
| Skill auto-trigger threshold ("even 1%") | Superpowers flowchart |

### `do-spec`

| Element | Source |
|---|---|
| 6 forcing questions (pain, wedge, hidden capability, 3 approaches, 4 premises, deletable) | gstack `/office-hours` |
| One question at a time + multiple choice preference | Superpowers `brainstorming` |
| Scope check before starting (decompose subsystems) | Superpowers `brainstorming` |
| Spec document at `docs/do/specs/YYYY-MM-DD-<slug>.md` | Path convention adapted from Superpowers `writing-plans` |
| "Push back on framing" example | gstack `/office-hours` (daily briefing → chief of staff example) |
| Don't auto-invoke next skill | Both — gstack's plan separation, Superpowers' brainstorming → writing-plans handoff |

### `do-plan`

| Element | Source |
|---|---|
| CEO review with 4 modes (Expansion/Selective/Hold/Reduction) | gstack `/plan-ceo-review` |
| Eng review (ASCII data flow, failure modes, test matrix) | gstack `/plan-eng-review` |
| Design review (0-10 across 4 dimensions, AI slop scan) | gstack `/plan-design-review` |
| DX review fallback for non-UI projects | gstack `/plan-devex-review` |
| 2-5 minute atomic tasks | Superpowers `writing-plans` |
| Files-touched section before task decomposition | Superpowers `writing-plans` |
| Checkbox tracking syntax | Superpowers `writing-plans` |
| RED/GREEN/REFACTOR per task | Superpowers `test-driven-development` |
| Decompose into multiple plans for independent subsystems | Superpowers `writing-plans` |

### `do-build`

| Element | Source |
|---|---|
| Iron Law 1: no code before failing test | Superpowers `test-driven-development` (verbatim philosophy) |
| Delete code written before tests | Superpowers `test-driven-development` |
| Worktree per feature, baseline green check | Superpowers `using-git-worktrees` |
| Fresh subagent per task | Superpowers `subagent-driven-development` |
| Two-stage review (spec compliance + code quality) | Superpowers `subagent-driven-development` |
| Severity tags (CRITICAL/MAJOR/MINOR/NIT) | Superpowers `requesting-code-review` |
| Context isolation principle (subagent gets only what it needs) | Superpowers (added April 2026) |
| TodoWrite per-task discipline (no batch completion) | Superpowers + gstack model-overlays |
| Rationalization rebuttals ("it's a one-line change", etc.) | Superpowers `test-driven-development` |
| Fallback for subagent-less harnesses | Superpowers `executing-plans` |

### `do-review`

| Element | Source |
|---|---|
| Severity-tagged findings | Superpowers `requesting-code-review` |
| Auto-fix CRITICAL/MAJOR with separate atomic commits | gstack `/review` |
| OWASP + STRIDE checklist, exploit-scenario requirement, false-positive exclusions | gstack `/cso` |
| Design re-rating + AI slop scan with screenshots | gstack `/design-review` |
| DX pass (TTHW, error message quality, magical moment) | gstack `/devex-review` |
| Cross-model second opinion offer | gstack `/codex` |
| Findings file at `docs/do/reviews/` | Do convention |
| Diff-range-only review | gstack `/review` |

### `do-ship`

| Element | Source |
|---|---|
| Verification gate (every checkbox, no TODOs, tests green, review clean) | Superpowers `verification-before-completion` |
| Real-browser QA, regression test per bug fix | gstack `/qa` |
| Coverage audit, bootstrap test framework if missing | gstack `/ship` |
| Docs sync auto-update | gstack `/document-release` |
| PR creation with structured description | gstack `/ship` |
| Deploy + canary watch (15 min) | gstack `/land-and-deploy` + `/canary` |
| Roll back on regression (don't debug in prod) | gstack ethos |
| Worktree cleanup | Superpowers `finishing-a-development-branch` |
| Squash vs merge-commit decision | Do convention from both |

### `do-retro`

| Element | Source |
|---|---|
| Per-sprint surprise/differently/loose-thread capture | gstack `/learn` |
| Weekly retro with shipping velocity + test health | gstack `/retro` |
| Promote recurring patterns to project-local skills | Superpowers `writing-skills` |
| New skills must fire in production before counted as "done" | Superpowers `writing-skills` (the RED/GREEN/REFACTOR for documentation principle) |
| `.do/learnings.md` as agent-readable memory | gstack `/learn` |

## Skills deliberately not adopted from upstream

These exist in gstack or Superpowers but were NOT pulled into Do — usually because they overlap with another adopted skill, or solve a problem Do handles differently:

| Upstream skill | Why not adopted |
|---|---|
| gstack `/office-hours` (as separate skill) | Folded into `do-spec` |
| gstack `/autoplan` (as separate skill) | Folded into `do-plan` |
| gstack `/plan-tune` | Marginal value once `do-plan` is rigorous |
| gstack `/design-consultation` | Optional companion, kept as `/do-design-consultation` for design-system-from-scratch work but not in main loop |
| gstack `/benchmark` | Specialized tool, kept available as `/do-benchmark` but not in main loop |
| gstack `/document-release` (as separate skill) | Folded into `do-ship` step 4 |
| Superpowers `executing-plans` | Folded into `do-build` as the subagent-less fallback |
| Superpowers `finishing-a-development-branch` | Folded into `do-ship` step 9 |
| Superpowers `dispatching-parallel-agents` | Replaced by Conductor + worktree model (more practical for human review) |
| Superpowers `condition-based-waiting` | Generic technique, available via `/do-investigate` |

## When upstream changes

When gstack or Superpowers ships a meaningful change to a skill Do has borrowed from:

1. Check this provenance map — which Do skill owns that element?
2. Read the upstream diff.
3. Decide: adopt, adapt, or reject?
4. If adopting, update the Do skill AND this provenance map.
5. Test the change with a small sprint before broad rollout.

## Versioning

Do skill files are independent from upstream — Do does not symlink to or vendor gstack/Superpowers files. This trades upstream-freshness for stability: when upstream renames a slash command or changes a flow, Do doesn't break. Cost: manual update.
