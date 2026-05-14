---
name: do-design-html
description: Use after a UI direction is approved or when the user asks to turn a design/mockup into production HTML/CSS. Prioritizes fidelity, responsive reflow, accessibility, and framework fit.
---

# Do Design HTML

Turn an approved visual direction into production-quality HTML/CSS. Fidelity and behavior matter more than clever code.

## Source of truth

Use the strongest available source:

1. Approved `/do-design-shotgun` direction
2. Design file, screenshot, or mockup
3. Existing design system component
4. Freeform user description

If sources conflict, ask which one wins.

## Implementation requirements

- Match spacing, hierarchy, typography, color, and interaction intent.
- Text must reflow on resize; avoid fixed heights for content containers.
- Layout must handle realistic content length, empty states, and narrow screens.
- Use semantic HTML and accessible labels.
- Prefer existing framework/components if the project has them.
- Add no dependency unless the project already uses it or the user approves.
- Keep generated CSS/HTML small and maintainable.

## Framework detection

Before coding, inspect the project shape:

- React/Next/Vite
- Svelte/SvelteKit
- Vue/Nuxt
- Static HTML
- Existing CSS system: Tailwind, CSS modules, plain CSS, design tokens

Follow the existing stack. Do not introduce a new styling system for one screen.

## Done condition

This skill is complete when the implemented UI matches the approved source of truth, responsive behavior is checked, and browser verification is reported or explicitly marked impossible.

## Verification

For frontend changes:

1. Start the dev server if available.
2. Open the UI in a browser.
3. Check desktop and narrow widths.
4. Check keyboard/focus basics.
5. Compare against the approved source of truth.

If browser verification is impossible, say so explicitly.

## Anti-patterns

- **Don't** hard-code heights that break with real text.
- **Don't** use screenshot-as-background or image-only UI.
- **Don't** sacrifice fidelity for abstraction.
- **Don't** introduce a design system during a one-off conversion.
- **Don't** claim visual success without seeing the UI.
