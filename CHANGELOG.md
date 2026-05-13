# Changelog

All notable changes to gf-do are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and
this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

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

### Known limitations

- Cross-cutting skills (`/do-investigate`, `/do-codex`,
  `/do-careful`, `/do-freeze`, `/do-guard`,
  `/do-design-shotgun`, `/do-design-html`) are referenced in
  the README but their SKILL.md files are not yet written. They will be
  added in 0.2.0.
- No automatic upstream-diff tracking; PROVENANCE.md must be updated by hand
  when gstack or Superpowers ship breaking changes.
- Tested on macOS and Linux only. Windows (Git Bash / WSL) untested.
