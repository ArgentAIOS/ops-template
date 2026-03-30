# Branching & Merge Rules

## Branch Naming

| Prefix | Purpose | Example |
|--------|---------|---------|
| `codex/*` | Implementation work (Codex agents) | `codex/add-auth-flow` |
| `fix/*` | Bug fixes | `fix/login-crash` |
| `feat/*` | New features | `feat/payment-integration` |
| `salvage/*` | Abandoned slice backup | `salvage/old-approach` |

**`main`** is the stable trunk. Never develop directly on it.

## Merge Rules

1. All work happens on feature branches
2. Merge to `main` only when the branch is verified working
3. Prefer fast-forward merges (`git merge --ff-only`)
4. If fast-forward fails, rebase the branch onto `main` first
5. Delete the branch after merge (both local and remote)

## Worktree Rules

1. Primary worktree stays on the active dev branch
2. Use a separate worktree for `main` validation if needed
3. Never have two worktrees on the same branch
4. Document every worktree in `slices/REGISTRY.md`
