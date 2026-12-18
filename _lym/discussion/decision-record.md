## Goal

```markdown
## Seen

`internal/creelcli`'s `TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker` failed on Neve
during a whole-tree tier2 call at `-p=8` under a load average of 83
(`docs/research/neve-gate-parallelism-bench.md`).
The failure was a creel socket answer that missed `brokerKeepWarmCap`, 3 s, in `internal/creelcli/smoke_broker_test.go`.

## Idea

Make the test's pass independent of machine load without a longer wait:
wait on the broker's answer as an event rather than racing it against the 3 s cap,
or move the steps that must end on the host's answer onto `brokerLoadedCap`, as the file already does for other roles.
The test must still pass under the load of a full `-p` gate.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-18): No test seam: the flake needs host load no test can produce on demand

Decision: The fix in a2c465632 lands without a red-first test: the smoke test's caller role takes the 30 s loaded cap and drops to 3 s only around the starts that assert a call ends at its cap.

Rationale: The defect is in the test's own cap, and it shows only under a load average near 83, which no test can make on demand; the changed test passing under load is the proof.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
