# gf-do

<p align="center">
  <strong>Product-development workflow skills for Claude Code.</strong><br />
  gstack judgment + Superpowers build discipline, packaged as one six-phase delivery loop.
</p>

<p align="center">
  <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <img alt="Claude Code Plugin" src="https://img.shields.io/badge/Claude%20Code-plugin-6E56CF?style=flat-square" />
  <img alt="License MIT" src="https://img.shields.io/badge/license-MIT-green?style=flat-square" />
</p>

---

## Why gf-do exists

gf-do is not "yet another skill pack". It's a deliberate synthesis of two production-grade frameworks, designed around one observation:

> gstack's `Think → Plan → Review → Ship` pipeline has **no Build skill** — the agent reverts to default mode for the most failure-prone phase. Superpowers' `Brainstorm → Plan → TDD → Subagent execution → Review` is rigorous in Build but thin on product judgment, design quality, and ops.
>
> **Do slots Superpowers' Build into gstack's lifecycle.** One framework, six phases, no overlap.

## The loop

```mermaid
flowchart LR
  SPEC["SPEC<br/>shape the work"] --> PLAN["PLAN<br/>decompose safely"]
  PLAN --> BUILD["BUILD<br/>TDD + subagents"]
  BUILD --> REVIEW["REVIEW<br/>quality gate"]
  REVIEW --> SHIP["SHIP<br/>verify + release"]
  SHIP --> RETRO["RETRO<br/>capture learning"]
  RETRO -. memory loop .-> SPEC
```

Each phase has a primary skill that orchestrates sub-skills. Skills can auto-trigger; use slash commands when you want to force a phase.

## Install

### Recommended: Claude Code plugin

Run these inside Claude Code:

```text
/plugin marketplace add GaoFei2025-0314/gf-do
/plugin install gf-do@gf-do-marketplace
/reload-plugins
```

Plugin commands are namespaced:

```text
/gf-do:do-spec
/gf-do:do-plan
/gf-do:do-build
```

### Optional: standalone user skills

Use this if you prefer short commands like `/do-spec` and `/do-build`:

```bash
git clone --depth 1 https://github.com/GaoFei2025-0314/gf-do.git ~/.claude/skills/gf-do
cd ~/.claude/skills/gf-do && ./setup
```

Then add the gf-do section to your project's `CLAUDE.md` (see `CLAUDE.md.snippet`).

## Skill catalog

| Phase | Command | Origin | What it does |
|---|---|---|---|
| SPEC | `/do-spec` | gstack `/office-hours` × Superpowers `brainstorming` | Six forcing questions, one at a time. Output: `docs/do/specs/YYYY-MM-DD-<feature>.md` |
| PLAN | `/do-plan` | gstack `/autoplan` × Superpowers `writing-plans` | CEO + engineering + design review, then TDD-shaped task decomposition |
| BUILD | `/do-build` | Superpowers `subagent-driven-development` + `test-driven-development` + `using-git-worktrees` | Worktree per feature, subagent per task, TDD enforced, two-stage review |
| REVIEW | `/do-review` | gstack `/review` `/cso` `/codex` `/design-review` × Superpowers `requesting-code-review` | Severity-tagged findings, obvious fixes, taste escalations, optional second opinion |
| SHIP | `/do-ship` | gstack `/ship` `/qa` `/land-and-deploy` × Superpowers `verification-before-completion` | Real-browser QA, coverage audit, PR, deploy, canary watch |
| RETRO | `/do-retro` | gstack `/learn` `/retro` × Superpowers `writing-skills` | Capture project patterns and promote repeated ones into new skills |

### Cross-phase support commands

These commands are available alongside the six-phase loop and can be used whenever their trigger appears. Plugin installs use namespaced commands, for example `/gf-do:do-investigate`; standalone installs use `/do-investigate`.

| Command | Origin | Purpose |
|---|---|---|
| `/do-investigate` | gstack `/investigate` | Root-cause debug: trace data flow, test hypotheses, stop after three failed fixes |
| `/do-debug-systematic` | Superpowers `systematic-debugging` | Four-phase root-cause analysis when obvious hypotheses run out |
| `/do-careful` `/do-freeze` `/do-guard` | gstack | Safety guardrails for destructive commands and edit scope |
| `/do-codex` | gstack | Independent review from a different model |
| `/do-design-shotgun` `/do-design-html` | gstack | UI exploration to production HTML pipeline |

### Bootstrap and internal skills

| Skill | Purpose |
|---|---|
| `using-do` | Loads Do routing, Iron Laws, and skill-selection rules at session start |
| `/do-build-tdd` | Internal RED/GREEN/REFACTOR discipline used by `/do-build` |

## Iron Laws

Three rules that cannot be rationalized away:

1. **No code before failing test.** If production code was written before its test was watched failing, the code is deleted. No exceptions. Applies to every BUILD task.
2. **No fix before investigation.** If a bug is reported, `/do-investigate` runs before any code change. Stops after three failed hypothesis fixes and asks the human.
3. **No ship without verification.** `/do-ship` cannot run until every plan checkbox is verified green and its QA verification step passes.

If a skill says "skip the Iron Law just this once" — that's the rationalization signal. Start over.

## Naming convention

- **gf-do** — the project, the repo, and the install directory. The `gf-` prefix is the author's namespace marker.
- **Do** — the methodology, used as shorthand throughout body text and Iron Law references.
- **`/do-*`** — standalone slash commands. The repo carries the author tag; the command palette stays short.
- **`do-*`** — skill `name:` fields in YAML frontmatter, matching the slash commands exactly.
- **`docs/do/`, `.do/`** — internal file paths. Short, no `gf-` prefix.

This is deliberate: the **repo name** (`gf-do`) carries the author tag long-term, but the **command palette** (`/do-*`) stays short because you type it often.

## What this is NOT

- Not a fork of either gstack or Superpowers — it's a methodology that borrows skill structure from both. The original repos are upstream.
- Not a way to dodge either framework's discipline. Do is stricter because it stacks both Iron Laws.
- Not for tiny patches. For typo fixes, just edit the file. Do starts paying off at "build a feature" complexity.

## Credits

- **Superpowers** by Jesse Vincent / Prime Radiant — MIT — https://github.com/obra/superpowers
- **gstack** by Garry Tan — MIT — https://github.com/garrytan/gstack

gf-do is released under MIT, same as both upstreams.
