---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: deferred
    reason: "The code has no reader that resolves a task's first row name and model before the run starts (grep of shedrecipe, beamcli, dobbyengine and battencli for a first-row accessor found none), and the review's own fix says to leave the code then. The parent must either record an entry that amends D10 so Dobby reserves with an empty kind and model, or have a first-row reader built outside this round and passed through Deps.AdmitStart."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "The review asked for a resume Prepare in the open-reservation row after the first Prepare. By then the reservation is already taken, so the resume case passes whether or not a resume may take a reservation. The row got the second fresh Prepare, and a new test, TestPrepare_ResumeLeavesTheWorktreesReservationOpen, resumes while the reservation is still open."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
---

# Fixer-report, round 1

F10 is a `decision`-class finding the parent holds; it is left out.

## Changes

One commit per finding or group, in the order below.

- F1: `shuttleengine.OpenResult` gained `RunDir`, which `StartSession` fills with the launch's run directory (the review's unverified fact: it was not exposed before).
  `pullrequest.Record` and `samplerengine.Record` gained `RunDir` (`run_dir`), written beside the strand fields.
  Both `ensureSession` paths set `spec.ResumeRunDir` from it.
  Tests: `TestRunner_StartSession` expects `RunDir`; the PR-Review session test expects the record's `RunDir` and a non-empty `ResumeRunDir` on the resume after a pause;
  `TestSamplerSession` expects the recorded and the resumed run directory.
  Red-checked: removing `RunDir` from `StartSession` failed `TestRunner_StartSession`;
  removing `ResumeRunDir` from the two paths failed the PR-Review pause-resume row, `TheStartedSessionsIdentityIsRecorded` (through the record's `RunDir`) and the sampler resume row.
  `recordComparison` leaves `RunDir` out for a wanted record that names no session, since it is a per-run temp path (`Loosened-Check` trailer on the commit).
- F2, F9: `docs/overview.md` names the six pacing keys in full and states the switch's real candidate rule.
- F4, F8: every listed "new auto worktree takes/gets" now says "fresh auto session" (account view line and its test expectations, `claudeengine/doc.go`, `accountkeeper.go`, `claudecli/cli.go`, `battencli`, `boardengine`, `hubgeom`, `beamcli`, `docs/reference/claude-accounts.md`);
  `claudeengine/doc.go` now says `ReserveAccount` runs a pick and records it in the session ledger.
- F5: `TestClaude_ReserveAccount` gained the interleaving subtest, two goroutines joined by a `sync.WaitGroup` on a fallback cap of 1, asserting one admission and one ledger reservation.
  Red-checked by making the admission ignore the ledger: the new subtest and `ASecondWorktreesReservationCountsTheFirstInItsForecast` failed.
  That break is coarser than the review's (moving the judgment outside `updateCacheRecord`'s hold); that finer break is not verified.
- F6: `TestPrepare_TakesTheWorktreesReservation`'s open-reservation row runs a second fresh `Prepare` and asserts its own `--launch` id and not the reservation id; red-checked by removing the `held.Taken` skip.
  `TestPrepare_ResumeLeavesTheWorktreesReservationOpen` is new; red-checked by letting a resume take a reservation (`mayTakeReservation: true`), and it failed on the taken reservation.
- F7: `_lym/landing/summary.md` carries `**Door:** one-way` and `**Blast radius:** runs`; `lym loom validate-description` answers `ok`.
- F11: `SwitchAccount` writes the run record after the row update.
- F12: `resolveLaunchAccount` releases a taken reservation when the final `accountLaunch` fails.
- F13, F14, F15: `startReady` clears the recorded account wait of every start record whose task was not asked this tick;
  the duplicated `BuildView` block is gone from the first admission subtest;
  the hold log line leaves out empty forecast parentheses.
  F13 test, `a task another hold then holds loses its recorded wait for account room`, red-checked by removing the clearing call, and it failed.
- Self-check follow-ups, each its own commit:
  `docs/reference/claude-accounts.md` line 205 and the board row label `nextAccountLabel` now say "fresh session";
  both resume paths name `rec.RunDir` only while the directory exists on disk, since the record travels with the pair's push and a run directory may be swept, and `state.WriteJSON` creates missing directories.
  `TestSamplerSession` gained the row for a swept run directory; both its resume rows were red-checked, one by dropping the assignment and one by dropping the existence check.

The gate (`lym gate test`, tier0) over the twelve changed packages passed after the changes; the final run covered `loomshed`, `landingshed`, `boardengine`, `battencli` and `beamcli`.

A later repair broke three comments the round added at sentence boundaries, one sentence per line, in `starts.go`, `accountreserve_test.go` and `accountverbs.go`;
it changed no code.

## Disputed

None.

## Deferred

- F3: see the `reason` above.
- Not a finding of the review: `internal/orchcli/start.go:857` (`resumeOrch`) sets `ResumeSessionID` with no `ResumeRunDir`, the same defect F1 names.
  It needs a run directory persisted in the orch's state, a design call for the parent.

## Self-check

- fix-consistency, LOW, `docs/reference/claude-accounts.md:205` stale wording: fixed as proposed.
- fix-consistency, LOW, `nextAccountLabel` still names a new worktree: fixed as proposed.
- fix-affected-set, LOW, same line 205 as above: merged, fixed.
- fix-affected-set, MEDIUM, `orchcli/start.go:857` resume without `ResumeRunDir`: deferred, see above.
- fix-proposal, MEDIUM, F11 leaves the mirror inconsistency when the run record write fails: no change.
  The review chose this order; a rollback write of the run record could itself fail, and the stale record then names the account the limit blocked, which a later limit handles correctly.
- fix-proposal, MEDIUM, a foreign or swept `RunDir` makes `resumeConfigDir` write under a missing path: fixed with the existence check.
- fix-proposal, LOW, F9 text omits the hub-letter and unrecorded-account details: no change, the sentence is accurate as written.
- fix-proposal, LOW, F13 leaves a wait on the three tick-wide early returns (catch-up owed, `beam.max_runs` of 0, ready beam): deferred.
  Clearing there needs a state read on every held tick, and the review listed the in-loop holds only.
- fix-proposal, LOW, F12: no defect found.
- fix-code-correctness, LOW, the F5 red-check breaks more than the lock hold: no change, stated above as unverified.
- fix-code-correctness, LOW, F11 mirror inconsistency: same as the fix-proposal entry.

All four forks returned reports; their files sit beside this report as `round-1-fixer-report.lens-<lens>.md`.

## Rulings

None.
