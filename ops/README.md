# Operations Hub

> **Every agent session starts here.** Read this file before touching code.

This is the operational source of truth for this project. It lives at
`ops/` in the repo root.

## How to Use This

1. **New session?** Read this file, then check `slices/REGISTRY.md` and `projects/ACTIVE.md`
2. **Starting work?** Claim your slice in `REGISTRY.md` before creating branches
3. **Finishing work?** Update `REGISTRY.md`, update `projects/ACTIVE.md`, write a log entry
4. **Need a process?** Check `runbooks/` before improvising
5. **Unsure about a rule?** Check `rules/` — they override your instincts

## Directory Layout

```
ops/
├── README.md              ← You are here. Orientation for all agents.
├── log/JOURNAL.md         ← Timestamped agent activity log (append-only)
├── projects/
│   └── ACTIVE.md          ← Current sprint board — what's in flight NOW
├── rules/
│   ├── never-do.md            Hard rules that override everything
│   ├── branching.md           Branch naming, merge rules
│   ├── tagging.md             Release tag conventions
│   ├── linear.md              Linear issue tracker integration
│   └── agent-coordination.md  Multi-agent conflict resolution
├── runbooks/                  Repeatable processes (add your own)
└── slices/
    └── REGISTRY.md            Who owns what slice, what state, what files
```

## The Three Rules

1. **Check before you act.** Read `REGISTRY.md` before creating branches. Read `ACTIVE.md` before starting work. Read the relevant runbook before running a process.

2. **Claim before you touch.** Register your slice in `REGISTRY.md` with: branch name, files you'll touch, your agent ID, and start time. If someone else owns those files, coordinate — don't override.

3. **Log when you're done.** Write a journal entry in `log/JOURNAL.md` with: what you did, what files changed, what's left, and any warnings for the next agent.

## Linear (Issue Tracker)

Linear is the external issue tracker. Codex agents use it via the Linear MCP plugin.
See `ops/rules/linear.md` for integration rules.

**Quick version**: Before significant work, find or create a Linear issue. Link the
issue ID (e.g., `PROJ-42`) in your journal entries, ACTIVE.md, and commit messages.

## Agent Identity Convention

When logging or claiming slices, identify yourself as:

```
[Agent] <type>:<session-hint> — <date>
Example: [Agent] claude-code:feature-auth — 2026-03-30
Example: [Agent] codex:fix-payment-flow — 2026-03-30
```
