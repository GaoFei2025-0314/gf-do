---
name: do-careful
description: Use when the session may run destructive commands or touch shared state. Warns before dangerous Bash operations such as force pushes, hard resets, recursive deletes, table drops, kubectl deletes, and destructive Docker commands.
---

# Do Careful

Safety mode for destructive operations. Warn before damage, then let the human decide.

## What to flag

Before running a command, pause and warn if it includes:

- `rm -rf` outside obvious generated/cache directories
- `git push --force`, `git push -f`
- `git reset --hard`
- `git checkout .`, `git restore .`
- `git clean -fd`, `git clean -fdx`
- `DROP TABLE`, `DROP DATABASE`, `TRUNCATE`
- `kubectl delete`, `helm uninstall`
- `docker rm -f`, `docker system prune`, destructive volume removal
- deleting branches, worktrees, buckets, databases, queues, or production resources

## Safe-ish exceptions

Do not interrupt for routine cleanup of generated local artifacts unless the path is ambiguous:

- `node_modules`
- `.next`
- `dist`
- `build`
- `.cache`
- `.turbo`
- `coverage`
- `__pycache__`

## Warning format

Use this exact shape:

```text
Careful: this command can <specific consequence>.
Command: `<command>`
Safer alternative: <alternative if one exists>
Proceed?
```

Wait for confirmation. A user can override.

## Done condition

Careful mode is active once you have warned on destructive commands and waited for confirmation before running them. No file changes are required by this skill.

## Scope

This is a guardrail, not a security boundary. It only changes assistant behavior. Shell commands, hooks, or external tools can still modify files.

## Anti-patterns

- **Don't** hide the consequence behind generic "this is risky" wording.
- **Don't** block harmless reads or status checks.
- **Don't** bypass the warning because the user approved a different destructive action earlier.
- **Don't** use destructive commands to recover from confusion.
