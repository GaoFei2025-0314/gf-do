---
name: do-freeze
description: Use when the user wants edits restricted to one file or directory. Establishes a session edit boundary: Read/Grep/Bash may inspect broadly, but Edit/Write must stay inside the frozen path unless the user changes the boundary.
---

# Do Freeze

Freeze edit scope. This prevents accidental drive-by changes while still allowing investigation.

## Setup

Ask for exactly one boundary if the user did not provide it:

```text
Which file or directory should I freeze edits to?
```

Normalize the boundary:

- Prefer repository-relative paths in the explanation.
- Treat directories with a trailing slash internally so `src/` does not match `src-old/`.
- If the boundary is a file, only that file may be edited.

## Enforcement

While frozen:

- `Read`, `Grep`, `Glob`, and diagnostic `Bash` can inspect outside the boundary.
- `Edit`, `Write`, and generated files must stay inside the boundary.
- If a necessary edit is outside the boundary, stop and ask the user to expand or replace the freeze.

## Refusal format

```text
Frozen: edits are limited to `<boundary>`, but this change would touch `<path>`.
Expand the freeze boundary?
```

Do not work around the freeze by using Bash to write files.

## Done condition

Freeze is active once the boundary is named and every future write outside it is refused until the user changes scope.

## Ending the freeze

The freeze ends when the user explicitly changes it, removes it, or starts a new session.

## Anti-patterns

- **Don't** silently edit adjacent files.
- **Don't** treat freeze as a security boundary; it is assistant discipline.
- **Don't** use broad boundaries like repository root unless the user asks.
- **Don't** block reads; freezing is about writes.
