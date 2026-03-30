# Agent Coordination

> How multiple agents (Claude Code, Codex, other LLM sessions) share the repo
> without stepping on each other.

## The Solution: Slice Registry

Before starting work, every agent MUST:

1. **Read `ops/slices/REGISTRY.md`** — see who owns what
2. **Claim a slice** — add your entry with branch, files, and agent ID
3. **Work within your slice** — only touch the files you claimed
4. **Release your slice** — update REGISTRY when done, move to "Completed"

## Conflict Resolution

If two agents need the same files:

1. **First claim wins.** The agent who registered first owns the slice.
2. **Coordinate via JOURNAL.** Write a log entry describing what you need.
3. **Never force.** Don't overwrite another agent's branch or files.
4. **Ask the user.** If you can't resolve it, flag it and wait.

## Communication via Journal

Agents communicate through `ops/log/JOURNAL.md`. This is append-only.

Pattern:
```markdown
## 2026-03-30 14:22 — [Agent] codex:feature-name

**Action**: What you did
**Branch**: codex/feature-name
**Files**: src/auth/, src/middleware/auth.ts
**Note to other agents**: Do NOT touch auth middleware until I'm done.
**Status**: IN PROGRESS
```

## Handoff Protocol

When an agent completes a session or runs out of context:

1. Update `REGISTRY.md` — mark slice as `completed` or `needs-continuation`
2. Write a journal entry with: what was done, what's left, any gotchas
3. If `needs-continuation`: leave branch clean (committed, pushed)
4. Update `projects/ACTIVE.md` if sprint state changed
