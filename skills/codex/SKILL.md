---
name: do-codex
description: Use when the user wants an independent cross-model second opinion, adversarial review, or architectural challenge. Runs Codex CLI if available, with strict filesystem boundaries and a focused prompt.
---

# Do Codex

Get an independent model read. Codex is a reviewer, not an implementer, unless the user explicitly asks for implementation.

## Modes

Choose one mode:

1. **Review** — inspect a diff and return pass/fail findings.
2. **Challenge** — argue against a plan, design, or assumption.
3. **Consult** — answer a focused technical question with repository context.

Ask which mode only if the user's request is ambiguous.

## Boundary first

Before invoking Codex, define the filesystem boundary in the prompt:

```text
Only inspect files under <repo/path>. Do not modify files. Do not run destructive commands. Report findings only.
```

For a diff review, include:

- Goal of the change
- Relevant diff or file list
- What kind of feedback is wanted
- What is out of scope

## Command shape

First check availability with `command -v codex`. If available, run the smallest command that passes the prompt. Use high reasoning only when the review is complex or the user asks:

```bash
codex "<focused prompt>"
```

If Codex CLI is not available, say so and offer to use `/do-review` or a Claude subagent second opinion instead.

## Done condition

This skill is complete when Codex's response has been classified into confirmed issues, human decisions, and false positives. Do not auto-apply fixes unless the user asked for implementation.

## Synthesis

After Codex returns, do not blindly accept it. Classify findings:

- Confirmed issue — fix or report
- Needs human decision — explain tradeoff
- False positive — note briefly and skip

## Anti-patterns

- **Don't** ask Codex to review the entire repository unless necessary.
- **Don't** send secrets, private transcripts, or unrelated files.
- **Don't** let Codex modify files during a review.
- **Don't** treat cross-model disagreement as automatically correct.
