---
name: do-design-shotgun
description: Use for UI exploration before committing to one direction. Generates multiple distinct design variants, compares them side by side, collects structured feedback, and iterates until one direction is approved.
---

# Do Design Shotgun

Explore breadth before polish. The goal is several meaningfully different directions, not one design with tiny variations.

## Inputs

Collect only what is needed:

- Product goal and target user
- Surface: page, component, flow, or email
- Brand constraints or design system references
- Content that must appear
- Device targets and accessibility constraints
- What should feel different from the current UI

If the brief is unclear, ask one clarifying question before generating variants.

## Generate variants

Create three to five distinct directions. Vary at least two of:

- Information architecture
- Visual density
- Layout rhythm
- Color/contrast strategy
- Interaction model
- Tone: utilitarian, premium, playful, editorial, command-center

For each variant, provide:

- Name
- Best use case
- Main tradeoff
- What to steal even if this variant is rejected

## Comparison board

Present variants side by side when tooling supports it. If not, write a compact comparison table and include screenshots or mockup links where available.

Feedback questions:

1. Which direction is closest?
2. What feels wrong?
3. What should be combined from another variant?
4. What must not survive into production?

## Done condition

This skill is complete when the user approves one direction or explicitly stops exploration. Hand off to `/do-design-html` only if production HTML is needed.

## Iteration

Iterate on the selected direction until the user approves it. Then hand off to `/do-design-html` if production HTML is needed.

## Anti-patterns

- **Don't** produce five near-identical layouts.
- **Don't** over-polish before direction is chosen.
- **Don't** ignore accessibility or responsive behavior.
- **Don't** jump to implementation before approval.
