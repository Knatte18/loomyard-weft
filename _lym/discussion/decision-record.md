## Goal

```markdown
## Seen (board tidy 20261205T111428Z)

In the `gocache-trim-auto` landing, eleven `TestArea` subtests in `internal/areacli` (tier2) failed the landing gate and passed on a second run of the same head, so no fixer ran.

## Idea

Find what makes them fail under the landing gate's load, such as a timeout, a shared resource or a race, and make them hold on the first run.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-05): No test seam: the TestArea hangup race is a scheduling race inside the test

Decision: Accept the fix in the test itself (e5cf2b93a, detachFromPane waits until the child has left the pane's session) with no red-first test: no test can fail deterministically on the merge base.

Rationale: The child dies of the pane's hangup only when it has not yet passed setsid(), which depends on scheduling; the writer reproduced it on base in local tier2 runs.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
