# Linear Integration Rules

> Linear is the external issue tracker. `ops/` is the on-disk coordination layer.
> They complement each other — neither replaces the other.

## When to Use Linear

Linear is **required** for:
- Significant implementation work (features, refactors)
- Release-facing work
- Bug fixes that affect users
- CI/CD changes

Linear is **optional** for:
- Quick config fixes
- Documentation-only changes
- Internal tooling tweaks

## Codex Agents and Linear

Codex agents use the Linear MCP plugin and should:

1. **Check Linear before starting work.** Search for existing issues.
2. **Create a Linear issue if none exists.**
3. **Record in Linear**: active branch name, acceptance criteria.
4. **Update Linear as work progresses**: current blocker, current commit/PR.
5. **Link Linear issue IDs in journal entries** (e.g., `PROJ-42`).

## How Linear and ops/ Relate

| Concern | Linear | ops/ |
|---------|--------|------|
| Issue tracking & assignment | Primary | Reference (link issue IDs) |
| Sprint planning | Primary | Mirror in `ACTIVE.md` |
| Branch/file ownership | Not tracked | `slices/REGISTRY.md` (primary) |
| Agent coordination | Not possible | `log/JOURNAL.md` (primary) |
| Process documentation | Not suited | `runbooks/` (primary) |
| Governance rules | Not suited | `rules/` (primary) |

## If Linear Is Unavailable

1. **Say so immediately** — don't pretend the work is tracked there
2. **Document in ops/** — the journal and ACTIVE.md become the temporary record
3. **Create the Linear issue retroactively** when access is restored
