# docs/drafts/

Work in progress only. One file per topic: `<topic>.md`, created by `/design`,
promoted into `../features/<name>.md` and deleted by `/build` at `DONE`. `/quick`
never creates a file here. `/audit` writes `audit-brief.md` and `audit-<zone>.md` here until
its items are routed.

## Layout of `<topic>.md`

```
Owner: @<github-username>      (shared projects only, always the first line)
Feature: <name>                (file in ../features/, new or existing)
Status: <STATE>
Phase: <n> next                (multi-phase /build only)
Building: <main | worktree path> @ <hash>   (/build Step 3 to 6, main-tree copy)

## Design                 designer: full spec after this topic, with acceptance criteria
## Open questions         `for coder` tag = technical unknown
## Review                 only when /design --review ran
## Tech plan              coder plan mode: files, approach, tests, answers
### For user              inside Tech plan: user-visible consequences, asked per .claude/asking.md
## Plan review            /build Checkpoint 2 reviewer
## Implementation notes   coder build mode, ≤2,500 chars
## QA                     qa findings table, overwritten each round
## Log                    append-only; entries ≤5 lines; one line per qa round
```

## Status

| Status | Meaning | Set by |
|---|---|---|
| `DRAFT` | design being written or awaiting approval | `/design` |
| `LOCKED` | design approved, tech plan pending | `/design` |
| `PLANNED` | tech plan approved, build pending or running | `/build` |
| `DONE` | built, qa passed or findings fixed/accepted; promote then delete | `/build` |

Changing a design at any status: `/design` again (amend mode).
