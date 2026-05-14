---
name: do-guard
description: Use when the user wants a safer session before risky work. Combines /do-careful destructive-command warnings with /do-freeze edit-boundary discipline for one file or directory.
---

# Do Guard

Guard mode = careful commands + frozen edit scope.

## Setup

Ask which file or directory should be editable if it was not provided:

```text
What file or directory should I restrict edits to for this guarded session?
```

Then announce:

```text
Guard active: I will warn before destructive commands and only edit inside `<boundary>`.
```

## Behavior

Apply both rules:

1. `/do-careful` for destructive Bash commands.
2. `/do-freeze` for Edit/Write scope.

Reads and searches may go outside the boundary. Writes may not.

## When work requires more scope

Stop and ask:

```text
Guard blocks this edit: `<path>` is outside `<boundary>`.
Should I expand the guarded boundary or leave this change out?
```

## Done condition

Guard is active once both behaviors are in force: destructive commands require confirmation and writes outside the boundary are refused.

## Deactivation

Guard ends when the user explicitly removes it or the session ends. If only the edit boundary should be removed, tell the user they can switch from `/do-guard` to `/do-careful` behavior.

## Anti-patterns

- **Don't** use Bash to bypass the write boundary.
- **Don't** warn vaguely; name the specific destructive consequence.
- **Don't** keep editing after guard blocks a path.
- **Don't** assume prior approval applies to a new destructive command.
