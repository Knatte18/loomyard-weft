## Goal

```markdown
From `docs/research/run-time-savings-study.md`, rank 3.

In the week of 2026-12-05 to 2026-12-11, round 1 returned BLOCKING in 108 of 296 reviewed darn runs; `blocking_escalates: true` sends that to the arbiter, and 66 circling decisions read `continue`.
Round 2 ran in 106 runs: review median 167 s, fixer 229 s in 69 of them, judge 21 s.
It raised a BLOCKING finding in 31 runs, only MEDIUM, LOW or NIT findings in 49, and nothing in 26.

Change: when round 1's fixer reports a BLOCKING finding fixed and the arbiter continues, let the Bouncer's verify pass (median 18 s) check that fix instead of a whole review round, and run round 2 only when it finds the fix incomplete.
First read the 31 round-2 BLOCKING findings: whether each was the round-1 finding left open or a new defect.
Saving: up to 4.9 minutes a round-2 run, 1.5 minutes a run.
Size: medium.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-11): Drop the code change: the read shows no saving

Decision: The run changes no code. It records its read of the round-2 runs in docs/research/run-time-savings-study.md under rank 3, as outcome declined with the figures, and updates that study's README index entry.

Rationale: The Bouncer already verifies BLOCKING fixes before escalation (closeVerifiedBlocking, internal/shedadapters/bouncerverify.go). 64 of 67 round-1 continues carry decision-class findings that need a fixer, and 17 of 31 round-2 BLOCKING findings are defects a verify of the round-1 fix would not see, so the proposed saving does not exist.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
