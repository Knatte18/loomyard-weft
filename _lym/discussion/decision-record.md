## Goal

```markdown
## Seen (2026-12-01)

`usage-limit-wait`'s Code-Review round 2 fixer report deferred a self-check finding (fix-proposal, MEDIUM):
once both writes of the relaunch record fail, the next successful `updateRelaunchRecord` write still drops a wait that ended in memory.

## Idea

Keep an ended wait in memory until a record write that includes it succeeds, and add a test where two writes fail and the third carries the ended wait.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
