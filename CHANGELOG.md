# Changelog

All notable changes to gf-do are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and
this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.0] — 2026-05-14

### Added

- 9 support skills:
  - `do-investigate` for Iron Law #2 root-cause investigation.
  - `do-debug-systematic` for the four-phase fallback debugging pass.
  - `do-careful`, `do-freeze`, and `do-guard` for destructive-command and edit-scope guardrails.
  - `do-codex` for cross-model second-opinion review.
  - `do-design-shotgun` and `do-design-html` for UI exploration and production HTML handoff.
  - `do-build-tdd` for the RED/GREEN/REFACTOR sub-skill used by `do-build`.

### Changed

- Updated README and `CLAUDE.md.snippet` to list cross-phase support skills as available commands.
- Fixed `do-build` to reference `do-build-tdd` instead of the missing `do-tdd` sub-skill.
- Bumped plugin metadata and `VERSION` to `0.2.0`.

### Known limitations

- No automatic upstream-diff tracking; PROVENANCE.md must be updated by hand
  when gstack or Superpowers ship breaking changes.
- Tested on macOS and Linux only. Windows (Git Bash / WSL) untested.

## [0.1.0] — 2026-05-13

Initial release. Methodology synthesis of gstack and Superpowers (the "Do" methodology).

### Added

- 7 skills covering the full sprint: `using-do` (bootstrap) and the six
  phase skills `do-spec`, `do-plan`, `do-build`,
  `do-review`, `do-ship`, `do-retro`.
- Three Iron Laws layered from both upstreams:
  1. No production code before a failing test (Superpowers TDD).
  2. No bug fix before investigation (gstack).
  3. No ship without verification gate (Superpowers).
- `setup` script: idempotent symlink installer into `~/.claude/skills/`.
- `CLAUDE.md.snippet`: paste-in routing block for project-level CLAUDE.md.
- `PROVENANCE.md`: line-level mapping of which Do element came from
  which upstream skill, for future upstream-tracking.
