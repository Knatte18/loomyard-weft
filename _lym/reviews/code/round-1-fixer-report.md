---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

# Fixer report, code round 1

## Changes

- **F1** (`0839b7669`): `contracts/orchrole/orch-role.md` has the orch report its holds in its pane, lift its own and leave the operator's.
  The held line is gone from `## Holding a run` and `## Reaching Slack`, and "or held round" from Knock-offs.
  The two comments the `fix` named as unverified, in `internal/dobbyengine/state.go` and `operatorposts.go`, did describe an orch's held line, and now say "a held line".
- **F2** (`99129caed`): `contracts/orchrole/role-run-calls.md` offers asking the operator for a whole tmux-tier run again.
- **F3** (no commit, the file is a run record): `_lym/landing/summary.md` reads `**Door:** one-way` and `**Blast radius:** hub`; `lym loom validate-description` passes.
- **F4** (`0918bbdd1`): the gate-hold fragment is the three lines the `fix` gives, with the slug in the pause command.
- **F5** (`c4c393603`): the glossary's settlement table entry no longer ties a stop class's verdict to the level.
- **F6** (`1265f704b`): `retryHeld` deletes an owed hold marked `escalated` without placing it.
  `TestModule_HoldsAHaltOnlyTheOperatorSettles` gained that case.
  Red-checked at tier 1 with the delete case disabled: it failed with `holds after an older build's escalated entry = [{slug:p note:round held}]; want none`.
- **F7** (`b55c43c5c`): `internal/arbiterstop/readers_integration_test.go` is restored without the level assertion.
  Red-checked at tier 1 with the not-a-Bouncer branch returning found: it failed with `found true, <nil>; want not found and no error`.

## Gate repair

The verify gate failed on `TestLoopIntegration_ChildTreeDiesWithLoop`, subtest "a lym end stops the run as deliberate": the second waiter's detail did not name the step in flight.

Cause, read from the code and the failure detail: a lym end signals the step loop and its step child together.
The loop can reap the child and clear it from its pid record before the signal ends the loop, so the dead-loop stop finds no step in flight.
The findings' fixes touched nothing in `internal/shedverbs`, and the clearing line predates them.

Repair (`30d8159f2`): `runChild` in `internal/shedverbs/loop.go` keeps the child in the pid record when SIGINT, SIGTERM or SIGHUP ended it and the watchdog did not kill it.

`TestLoopIntegration_ASignalledChildStaysRecordedInFlight` pins both sides without depending on the race.
Red-checked at tier 1 with the record always cleared: the signalled row failed with `child recorded false; want read and recorded true`.
With the repair, the whole `internal/shedverbs` package passes at tier 1, and `lym gate test --guards ./internal/shedverbs` passes.

The self-check forks ran before this repair and did not see it.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, `docs/overview.md` still gave an orch's `held` line as the example of another sender's post: fixed (`ca60d5bb5`).
- fix-proposal, LOW, the restored readers test kept a name claiming it reads the task worktree: fixed (`e566e9f1d`), renamed to `TestNewReaders_FindNoEscalationAtARowThatIsNoBouncer`.

## Disputed

## Deferred

## Rulings
