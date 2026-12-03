---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "Restore also puts the worktree's account row back, not account.json alone, since the row had already moved to an account the orch never ran on. It also runs when the re-listing itself fails, because leaving a live orch under a moved record is the defect, while restoring a removed strand's record is corrected by a later check."
  - id: F3
    disposition: fixed-differently
    reason: "The proposed warning text says the orch runs on as it is, which is false for a dead orch, so the dead-strand branch gives its own ending. The check runs only when the orch state records the listed strand, since otherwise the resumed session and run directory belong to another strand."
  - id: F4
    disposition: fixed-differently
    reason: "Besides comparing the persisted strand, the restart is dropped when reed no longer lists the strand: stop removes it without changing the state's strand, so the proposed comparison alone would relaunch a stopped orch."
  - id: F5
    disposition: fixed-differently
    reason: "LookupOrchAccount was not used: it walks the places above, so an unrelated fault or an absent beam there would refuse a set, and a local empty value, which shadows the written file, would read as unset. The new dobbyengine.OwnAccountFile reads only the worktree's own files, and the same refusal covers beam.task_account when set would write it."
  - id: F6
    disposition: fixed-differently
    reason: "The renewal row is a tier1 test in internal/orchcli over a real hub rather than in internal/shuttleengine's runner tests, so one test drives Runner.RenewAccount, the claude engine and the orchcli wiring; the runner tests could only drive a fake engine."
  - id: F7
    disposition: fixed-differently
    reason: "Setting a letter in the prime would not exercise the beam head override, since a beam with no account of its own resolves to the prime's either way. The test sets beam.account in a beam made with hubforge.AddPairWith, removes the task_account the pair inherited, and asserts the task account set writes there."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed-differently
    reason: "Comparing warning counts across renewOrchAccount would also fail a successful relaunch that warned, so the move fails only when nothing was relaunched and a warning stands, which only a failed renewal produces."
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed-differently
    reason: "The added sentence alone left the comment saying a live strand with a live watcher is left alone, so the first sentences were rewritten; the lym beam start help, which made the same claim, was changed too."
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed-differently
    reason: "Returning before settleRow would leave the worktree's row showing a superseded setting when the number does not change. The row is still settled, through the new writeSettledRow, and the pick is recorded only when the run moves, which also needs no second resolution."
---

# Fixer report, code round 1

## Changes

- F1: `renewOrchAccount` resumes the session the orch state holds for the strand, and the run's session only when it holds none.
- F2: `AccountRenewal.Restore` puts back `account.json` (or removes it) and the account row; `restoreRunAccount` runs it when a relaunch or state load fails and the strand may still run.
- F3: the `StartRelaunch` branch checks the recorded, listed strand's run before the resume.
- F4: the watcher's restart runs in `restartForWatcher` under `start.lock`. The restart contract, its logs and the texts naming who holds the lock (`stop`, `status`) follow.
- F5: `account set` refuses when the local override file holds a key it would write.
- F6: `internal/orchcli/moveaccount_integration_test.go` runs the `move-account` verb behind a real process (`cmd /c more` on Windows, not run here) and the wired renewal over a run recorded on `default`.
- F7: the `account set` test, renamed `TestSetPlaceAccount_MovesTheOrchAndKeepsTheTasksAccount`, covers a beam.
- F8: the change description reads one-way and hub, and describes the fixes; `lym loom validate-description` passes.
- F9: a failed renewal makes the detached move return an error.
- F10: the move-start error also names the written `beam.task_account`.
- F11, F12: doc comment and help text.
- F13: a renewal that moves nothing records no pick.

### Red checks

Each was run with the covered code broken, failed as stated, and was restored.

- `TestStart_LiveOrchAccountCheck`: the state-session row resumed `sess-1` with the F1 condition removed; the failed-relaunch row saw `restores = 0` with the restore call removed.
- `TestClaude_RenewLaunchedAccount`: the moved rows read the moved record after a no-op `Restore`; they read the moved row with the `restoreRow` call removed.
- `TestMoveAccountVerb_RelaunchesOnlyOnceTheStartingProcessHasExited`: with `awaitExit` removed, the wait never ran (`-1` starts observed).
- `TestWiredRenewal_MovesARunRecordedOnTheDefaultAccount`: failed with `Runner.RenewAccount` returning no session id.
- `TestSetPlaceAccount_MovesTheOrchAndKeepsTheTasksAccount`: with the beam head override removed, the task account written was `auto`, not `B`.

### Gate

The tier1 run over the changed packages passed before the round's gate ran.
The round's gate then reported comment lines the round added that wrapped inside a sentence or reached 120 characters, and ran no test.
Those comments, in `internal/dobbyengine`, `internal/orchcli`, `internal/orchengine` and `internal/shuttleengine/claudeengine`,
are rewritten one sentence per line.
The repair changes comments only; `gofmt -l` and `go vet` on those packages check it, and no test was rerun after it.

### Observation, outside the findings

A new beam pair in the F7 fixture started with the prime's `beam.yaml`, including its `task_account`.
If `lym beam create` does the same, such a beam does not follow a later `account set` in the prime as `docs/reference/claude-accounts.md` describes for a beam with no `account` of its own.
This behaviour predates the fix and was not verified against `beam create`.

## Self-check

- fix-consistency 1, LOW, restart contract and log against the dropped restart: fixed.
- fix-consistency 2, LOW, `start.lock` holder texts: fixed.
- fix-consistency 3, LOW, dead-strand wording wider than the code: fixed.
- fix-consistency 4, LOW, mid-phrase line breaks: fixed.
- fix-code-correctness 1, LOW, restart contract and log: fixed (same as fix-consistency 1).
- fix-code-correctness 2, LOW, `cat` with no platform branch: fixed.
- fix-proposal 1, LOW, `startOrch` doc comment: fixed.
- fix-proposal 2, LOW, `stop` refusal names the wrong holder: fixed (same as fix-consistency 2).
- fix-proposal 3, LOW, F13 left the row stale: fixed differently from F13's proposal, as its disposition says.
- fix-proposal 4, LOW, `Restore` left the row moved: fixed. The pick record of a moved renewal whose relaunch then fails stays in the ledger.
- fix-affected-set 1, LOW, `lym beam start` help: fixed.
- fix-affected-set 2, LOW, restart contract: fixed (same as fix-consistency 1).
- fix-affected-set 3, LOW, `start.lock` holder texts: fixed (same as fix-consistency 2).
- fix-affected-set 4, LOW, local empty `task_account` shadows the write: fixed.

## Disputed

## Deferred

## Rulings
