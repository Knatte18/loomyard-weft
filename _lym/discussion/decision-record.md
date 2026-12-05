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

### Added after Discussion (arbiter, 2026-12-05): No test seam: recreated-ticket removal in heldTickets

Decision: The removal in heldTickets (internal/gateslot/priority.go) of a ticket file the probe's own shared lock created again, after its waiter dropped the ticket between the listing stat and the lock, has no test that pins it. No test builds a seam between that stat and the lock. Only the final queue-files assertion of TestWaiters_DescribeEveryWaiterWhoseTicketIsHeld catches a regression, and only when the race fires during it.

Rationale: The window between os.Stat and lock.TryAcquireReadLock in heldTickets cannot be driven from a test without adding a test-only hook to the gate slot's probe path, which this flake fix does not need. The removal is checked by identity and modification time, which the round-1 review and its verification read against the code (finding F3, Code-Review round 1).

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class design, severity BLOCKING, open in rounds 1)
  - F3 (class decision, severity LOW, open in rounds 1; answered since by: No test seam; No test seam: recreated-ticket removal in heldTickets)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
