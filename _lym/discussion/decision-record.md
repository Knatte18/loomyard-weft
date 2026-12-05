## Goal

```markdown
## Seen (board tidy 20261205T111428Z)

In the `area-abi9-proof` landing, `internal/gateslot TestWaiters_DescribeEveryWaiterWhoseTicketIsHeld` and `internal/kwinplace TestAcquireWithin` (tier2) failed the landing gate and passed on a second run of the same head.

## Idea

Find the timing either test depends on under load and make it hold on the first run.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-05): No test seam

Decision: No test seam for the recreated-ticket removal in heldTickets: the window between the listing stat and the lock has no seam, and only the final queue-files assertion of TestWaiters_DescribeEveryWaiterWhoseTicketIsHeld catches a break, when the race fires.

Rationale: Building a seam between a stat and a lock adds a test-only hook for one race; the operator prefers few broad tests over a seam per corner (2026-12-01), as for areacli-testarea-landing-flake.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
