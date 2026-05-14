---
name: do-retro
description: Use after /do-ship completes, weekly across all features, or whenever the same kind of issue has surfaced multiple times. Captures per-project patterns into .do/learnings.md, runs a retro on shipping velocity and test health, and (when a pattern recurs) promotes it into a new project-local skill. Fuses gstack's /learn + /retro with Superpowers' writing-skills.
---

# Do Retro

The point of Do is that quality compounds across sprints. A pattern that bit you once will bite you again — unless you capture the lesson somewhere the next sprint will see.

## Three modes

```
digraph do_retro {
  "Trigger" -> "Mode?";
  "Mode?" -> "single-sprint" [label="after /do-ship"];
  "Mode?" -> "retro" [label="weekly or on demand"];
  "Mode?" -> "skill-promotion" [label="pattern recurred 3+ times"];
  "single-sprint" -> "Append to .do/learnings.md";
  "retro" -> "Generate retro report";
  "skill-promotion" -> "Write new skill under .claude/skills/";
}
```

## Mode 1 — Single-sprint capture

Run right after `/do-ship`. Ask the user three questions:

1. **What surprised you?** Something that didn't go as expected. (Slow, fast, broke, worked unexpectedly well.)
2. **What would you do differently?** If you had to ship this feature again from scratch, what's the one thing you'd change?
3. **What's the loose thread?** Something deferred, something half-done, something you noticed in passing.

Append to `.do/learnings.md`:

```markdown
## <YYYY-MM-DD> — <feature-slug>

**Surprise**: <one paragraph>
**Differently**: <one bullet>
**Loose thread**: <if any>
```

Keep it short. This file is read by future `/do-spec` and `/do-plan` runs.

## Mode 2 — Weekly retro

Run on demand (e.g., Friday afternoon). Computes from `git log`, `.do/learnings.md`, and CI history:

- **Shipped this week**: features merged + LOC delta + PR count
- **Test health**: did suite size grow? did test runtime drift? any flaky tests?
- **Time per phase**: avg minutes in SPEC / PLAN / BUILD / REVIEW / SHIP / RETRO — where's the bottleneck?
- **Iron Law violations**: count of times TDD was overridden (per CLAUDE.md log)
- **Recurring surprises**: patterns appearing 2+ times in `.do/learnings.md`
- **Growth opportunity**: one suggestion for the next week — what to invest in

Write to `docs/do/retros/YYYY-MM-DD.md`. Then ask: *"Anything from this retro you want to promote into a skill?"*

## Mode 3 — Skill promotion (the writing-skills part)

When a pattern has shown up in `.do/learnings.md` three or more times, it's a candidate for promotion to a project-local skill.

Examples:
- "Every time we add a new API endpoint, we forget to add the rate-limit middleware." → skill `add-api-endpoint` that includes the rate-limit step
- "Every time we touch the auth flow, a token refresh edge case appears." → skill `auth-flow-changes` with checklist of auth invariants
- "Every time we modify the database schema, a migration ordering bug appears." → skill `schema-migration` with the ordering rules

To write a new skill:

1. Create `.claude/skills/<skill-name>/SKILL.md`
2. YAML frontmatter: `name`, `description` (when-to-use phrasing)
3. Body: the pattern, the failure mode it prevents, the steps
4. Test it: in the next relevant sprint, observe whether it auto-triggers and whether the failure stayed away
5. After it works once → keep it. If it didn't fire when it should have, fix the `description`

This is Superpowers' writing-skills discipline. The skill is not "done" until it has fired in production and prevented the failure it was written to prevent.

## What lives where

- `.do/learnings.md` — per-project, append-only, lightweight. Read by SPEC and PLAN.
- `docs/do/retros/` — per-week summaries. Read by humans.
- `.claude/skills/` — promoted skills. Read by the agent automatically.
- `~/.do/global-learnings.md` (optional) — cross-project lessons you want everywhere.

## Anti-patterns

- **Don't** write a skill from one bad incident. Wait for the pattern.
- **Don't** dump every learning into a skill. Most learnings stay in `.do/learnings.md` and that's correct.
- **Don't** retro without numbers. "We felt slow this week" → check the actual phase timings.
- **Don't** silently let surprises stack up. A surprise that doesn't get captured will repeat.

## When to skip

If a sprint was trivial (typo fix, dependency bump, single-task feature), skip `/do-retro`. The overhead isn't worth it. Do retros are for sprints that taught you something.
