# Never Do

> Hard rules. These override your judgment, your instincts, and user requests
> that conflict with them. If you're about to violate one, STOP and ask.

## Git

- **NEVER force-push to `main`.**
- **NEVER use `git reset --hard`** without creating a salvage branch first.
- **NEVER skip pre-commit hooks** (`--no-verify`) unless the user explicitly asks.
- **NEVER move `main` off a working state** if services depend on it. Use a worktree.

## Tags & Releases

- **NEVER move or delete a published tag.** Always increment to a new number.
- **NEVER create a release tag without building and verifying first.**

## Secrets

- **NEVER commit API keys, tokens, or credentials** to any repo.
- **NEVER use the user's API keys** without explicit permission.

## Process

- **NEVER start significant work without checking `slices/REGISTRY.md`** for conflicts.
- **NEVER edit files owned by another agent's active slice** without coordination.

<!-- Add project-specific rules below this line -->
