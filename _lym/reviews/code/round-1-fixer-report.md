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

# Fixer-report, code review round 1

## Changes

Commits, one per group of findings that share a changed file:

- `f7500666e` F1, F7 (`internal/reportengine/orchsettles.go`, `weeks_test.go`):
  - `settleTimeOf` ends a settle at `movedOnAt` of the next non-Run-Shed entry: its `StartedAt`, else its `At`, never `LastAt`.
  - `stopIndexOf` derives the stop index, and `computeOrchSettles` keeps the hand-back with the latest `At` per stop index and source.
  - The orch-settles row gives the entries after each stop a `StartedAt` earlier than their `At`, adds a second hand-back at an existing index, and asserts the gate-red median 465 s as a literal with `Settled` 2 unchanged.
- `a9691b29d` F2 (`internal/hubevents/importance.go`, `doc.go`, `hubevents_test.go`, `internal/reportcli/digest.go`):
  - `KindSettle` and `KindTriage` left `importantKinds`; the comments, package doc, flag text and Long help follow.
  - `TestImportant` gains a `tackler` settle (important), a `go-rule` settle (routine) and a dobby triage (routine).
- `4e6fb1e11` F6 (`internal/hubevents/replayer.go`): a digest that does not write is logged with `logger.Warn` and fails nothing; `Apply`'s doc says so.
- `2dea131a8` F3, F4 (`contracts/orchrole/role-triage.md`, `orch-role.md`, `README.md`):
  - Triage coverage at `full` and the `triage_skip` exclusion are worded.
  - `role-triage.md` gains the bullet for setting `triage_skip` and the bullet for reading `digest.md` or `lym report digest --important`.
- `447ad8dc0` F5 (`pattern/PATTERN-hub-events.md`): the append commits `digest.md` with the record, and the replayer claims and re-renders it.
- `1e50244ec` F3 follow-up from the self-check: `internal/beamcli/doc.go` and `docs/overview.md` carry the same full-level coverage wording.

The change description `_lym/landing/summary.md` was edited for F1, F2 and F7 and passes `lym loom validate-description`.
It is a `_lym` record, so it is not committed.

Gate: `lym gate test ./internal/reportengine ./internal/hubevents ./internal/reportcli` passed, 282 of 285 with 3 skipped, before the commits.
`lym loom lint-comments` passes.

### Red-checks

Each break was made in the working tree after the commits, run through `lym gate test` tier0, and restored; `git diff` was empty afterwards.

- `TestCompute_Weeks` orch-settles row: `movedOnAt` ignoring `StartedAt` failed it on the medians.
- `TestImportant/AGoRuleSettleIsRoutine` and `TestImportant/ADobbysTriageIsRoutine`: `KindSettle` and `KindTriage` back in `importantKinds` failed both with `Important(...) = true; want false`.
- `TestCompute_Weeks` orch-settles row: keeping the first hand-back per stop instead of the latest failed it on the medians.

## Self-check

Forks: `fix-code-correctness`, `fix-consistency`, `fix-proposal` and `fix-affected-set` all returned a report.

- fix-code-correctness, LOW, a negative settle time when a hand-back is later than the next entry's `StartedAt`: no change.
  - The fork found no writer that produces the order, and a step cannot begin before its predecessor's stop is settled.
  - A guard would special-case an ordering nothing writes (code-quality's no-unreachable-state rule).
- fix-consistency, LOW, `internal/beamcli/doc.go:21` lacks the full-level coverage: fixed.
- fix-consistency, LOW, `internal/dobbyengine/doc.go:634`: no change.
  - `fix-affected-set` read the next lines, and `doc.go:636` already gives the `full` rule.
- fix-consistency, LOW, `docs/overview.md:2158` omits bug: fixed.
- fix-affected-set, LOW, `internal/beamcli/doc.go:21`: merged with the fix-consistency finding above, fixed.
- fix-affected-set, LOW, `docs/overview.md:2158`: merged with the fix-consistency finding above, fixed.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
