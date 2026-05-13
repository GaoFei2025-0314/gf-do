# Contributing to gf-do

gf-do is opinionated. Contributions are welcome, but the bar is high because
every change has to keep the two upstream philosophies (gstack + Superpowers)
internally consistent.

## What's in scope

- **Bug fixes** to existing SKILL.md files — wrong path, broken example,
  contradiction with another skill.
- **Clarifications** that reduce agent confusion — better triggering
  description, tighter anti-pattern list.
- **New cross-cutting skills** listed in CHANGELOG's "Known limitations"
  but not yet written (`/do-investigate`, `/do-codex`, etc.).
- **Documentation** improvements (README, PROVENANCE, CONTRIBUTING).
- **Setup script** improvements (Windows support, error handling).

## What's out of scope

- **New phases.** The sprint is six phases. Adding a seventh requires
  rethinking the whole flow, not a PR.
- **Weakening the Iron Laws.** The Iron Laws are non-negotiable by design.
  If you want them off for your project, set the override in your CLAUDE.md.
- **Vendoring upstream code.** gf-do is a methodology synthesis, not a
  fork. Skills must be original prose; the *patterns* are credited in
  PROVENANCE.md.

## Before opening a PR

1. **Read PROVENANCE.md.** Every existing element traces back to an upstream
   skill. If your change touches one of those, note which upstream skill
   it relates to in the PR description.
2. **Test it.** Apply your skill change in a real project sprint. The PR
   should mention what you built with it, even briefly. Untested skills
   regress silently.
3. **Keep skills focused.** A SKILL.md should fit comfortably in a single
   context window (target: under 250 lines). If it grows past that, split
   it.
4. **Update CHANGELOG.md** under an `[Unreleased]` section.

## SKILL.md conventions

Every SKILL.md must have:

- A YAML frontmatter with `name:` (kebab-case, `do-` prefix) and
  `description:` (one paragraph, present-tense, includes the "use when"
  trigger phrase).
- A flowchart for any skill with branching logic (use the `digraph` style
  from existing skills; it renders in tools that understand Graphviz and
  is readable as plain text otherwise).
- An "Anti-patterns" section listing 4–6 specific things the agent should
  not do.
- A "Done condition" or hand-off line explaining what the next step is and
  whether the next skill auto-invokes (default: no, the human invokes it).

## Naming

- Skills and slash commands: `do-<phase>` (e.g., `do-spec`, `/do-build`)
- Sub-skills if needed: `do-<phase>-<subskill>` (e.g., `do-build-tdd`)
- Bootstrap skill: `using-do`
- Repo and install directory: `gf-do` (author-tag preserved)
- Internal file paths (`docs/do/`, `.do/`) drop the `gf-` prefix — short over branded

## License

By contributing, you agree your contribution is licensed under the project's
MIT License.

## Credits

When your contribution adapts an idea from an upstream skill, add a row to
PROVENANCE.md so future maintainers can trace it.
