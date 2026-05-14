# gf-do

English | [简体中文](README.zh-CN.md)

> A product-development workflow framework for Claude Code that fuses **gstack** (role-based judgment) with **Superpowers** (TDD discipline + subagent execution).
>
> Authored by 高飞. The repo carries the `gf-` author tag; daily commands are just `/do-*`.

gf-do is not "yet another skill pack". It's a deliberate synthesis of two production-grade frameworks, designed around one observation:

> gstack's `Think → Plan → Review → Ship` pipeline has **no Build skill** — the agent reverts to default mode for the most failure-prone phase. Superpowers' `Brainstorm → Plan → TDD → Subagent execution → Review` is rigorous in Build but thin on product judgment, design quality, and ops.
>
> **Do slots Superpowers' Build into gstack's lifecycle.** One framework, six phases, no overlap.

## The sprint

```
SPEC ──→ PLAN ──→ BUILD ──→ REVIEW ──→ SHIP ──→ RETRO
   │                                                │
   └────────────── memory loop ◀────────────────────┘
```

Each phase has a primary skill that orchestrates sub-skills. Skills auto-trigger; you only type a slash command if you want to force one.

## Skill catalog

| Phase | Command | Origin | What it does |
|---|---|---|---|
| SPEC | `/do-spec` | gstack `/office-hours` × Superpowers `brainstorming` | 6 forcing questions, one-at-a-time, multiple-choice when possible. Output: `docs/do/specs/YYYY-MM-DD-<feature>.md` |
| PLAN | `/do-plan` | gstack `/autoplan` × Superpowers `writing-plans` | Runs CEO + eng + design review on the spec, then decomposes into 2–5 min TDD-shaped tasks with RED/GREEN/REFACTOR markers |
| BUILD | `/do-build` | Superpowers `subagent-driven-development` + `test-driven-development` + `using-git-worktrees` | **The Iron Law applies here.** Worktree per feature, subagent per task, TDD enforced, two-stage review per task |
| REVIEW | `/do-review` | gstack `/review` `/cso` `/codex` `/design-review` × Superpowers `requesting-code-review` | Severity-tagged findings, auto-fix obvious, escalate taste decisions, optional cross-model second opinion |
| SHIP | `/do-ship` | gstack `/ship` `/qa` `/land-and-deploy` × Superpowers `verification-before-completion` | Real-browser QA, coverage audit, PR, deploy, post-deploy canary watch |
| RETRO | `/do-retro` | gstack `/learn` `/retro` × Superpowers `writing-skills` | Capture per-project patterns; promote repeated patterns to new skills |

### Cross-cutting

| Command | Origin | Purpose |
|---|---|---|
| `/do-investigate` | gstack `/investigate` | Root-cause debug: trace data flow, test hypotheses, stop after 3 failed fixes, auto-freeze the module |
| `/do-debug-systematic` | Superpowers `systematic-debugging` | 4-phase RC analysis when `/do-investigate` runs out of obvious hypotheses |
| `/do-careful` `/do-freeze` `/do-guard` | gstack | Safety guardrails — warn before destructive commands, lock edits to one dir |
| `/do-codex` | gstack | Independent review from a different model (Codex CLI) |
| `/do-design-shotgun` `/do-design-html` | gstack | UI exploration → production HTML pipeline |

## Iron Laws

Three rules that cannot be rationalized away:

1. **No code before failing test.** (Superpowers) If production code was written before its test was watched failing, the code is deleted. No exceptions. Applies to every BUILD task.
2. **No fix before investigation.** (gstack) If a bug is reported, `/do-investigate` runs before any code change. Stops after 3 failed hypothesis fixes and asks the human.
3. **No ship without verification.** (Superpowers `verification-before-completion`) `/do-ship` cannot run until every plan checkbox is verified green and `/do-qa` passes.

If a skill says "skip the Iron Law just this once" — that's the rationalization signal. Start over.

## Install

Install gf-do as a Claude Code plugin:

```text
/plugin marketplace add GaoFei2025-0314/gf-do
/plugin install gf-do@gf-do-marketplace
/reload-plugins
```

Plugin commands are namespaced, for example `/gf-do:do-spec` and `/gf-do:do-build`.

If you prefer short commands like `/do-spec`, install gf-do as standalone user skills instead:

```bash
git clone --depth 1 https://github.com/GaoFei2025-0314/gf-do.git ~/.claude/skills/gf-do
cd ~/.claude/skills/gf-do && ./setup
```

Then add the gf-do section to your project's `CLAUDE.md` (see `CLAUDE.md.snippet`).

## Naming convention

- **gf-do** — the project, the repo, and the install directory. Use this in formal contexts (GitHub URL, install instructions). The `gf-` prefix is the author's namespace marker.
- **Do** — the methodology, used as shorthand throughout body text and Iron Law references.
- **`/do-*`** — every slash command. The repo carries the author tag; the command palette stays short. `/do-spec`, `/do-plan`, `/do-build`, `/do-review`, `/do-ship`, `/do-retro` — six characters of prefix, no more.
- **`do-*`** — skill `name:` fields in YAML frontmatter, matching the slash commands exactly.
- **`docs/do/`, `.do/`** — internal file paths. Short, no `gf-` prefix. They're typed by hand often; namespace noise would compound.

This is a deliberate separation: the **repo name** (`gf-do`) carries your author tag long-term, but the **command palette** (`/do-*`) stays short because you type it dozens of times a day.

## What this is NOT

- Not a fork of either gstack or Superpowers — it's a methodology that borrows skill structure from both. The original repos are upstream.
- Not a way to dodge the discipline of either. If anything, Do is stricter because it stacks both Iron Laws.
- Not for tiny patches. For typo fixes, just edit the file. Do starts paying off at "build a feature" complexity.

## Credits

- **Superpowers** by Jesse Vincent / Prime Radiant — MIT — https://github.com/obra/superpowers
- **gstack** by Garry Tan — MIT — https://github.com/garrytan/gstack

gf-do is released under MIT, same as both upstreams.
