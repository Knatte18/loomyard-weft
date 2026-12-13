---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/starts.go#firstPassExited
    summary: StartState.BoardSynced outlives the retry it was set for, so a later deferred board push of the same unchanged entry is refused with a notice and no board sync, after an intervening driver-live, covered, origin-wait or other refused exit
    fix: "In `firstPassExited` (internal/dobbyengine/starts.go), before the `switch`, when the pass left no status file (`!claimed`) and `exit.Code != PassExitBoardPushDeferred`, clear the flag through `d.updateStart(slug, func(s *StartState) { s.BoardSynced = false })`, logging a failed write with `logger.Warn` as the neighbouring branches do. The claimed and exit-0 branches already reset the record to `StartState{}`, and `syncBoardForStart` is the flag's only writer, so the flag then marks only the retry that directly follows its sync. Keep the second-strike path as it is: an exit 83 with the flag set still falls to `refusedStart`. Update the `BoardSynced` doc in internal/dobbyengine/state.go to say the flag holds only until the entry's next first-pass exit of another kind. Optionally add one assertion to the existing deferred-push subtest of `TestStartReady_RefusalsAndBackoff` in internal/dobbyengine/starts_test.go: a deferred exit, then a `PassExitDriverLive` exit, then a deferred exit syncs twice; unverified that the harness's backoff lets that third pass spawn within the subtest's ticks without advancing the clock past the driver-live backoff."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/battencli/catchup.go:31
    summary: the catchUpRefusal doc still says a pass exits with one code for an unreachable origin and another for any other cause, and that dobby reads neither as a failing pass, though the diff adds a third code for a deferred board push
    fix: "In internal/battencli/catchup.go, replace the two doc lines under `catchUpRefusal is the refusal of a pass whose catch-up failed or stopped before it acted on the run.` with: `// A pass exits with one code on this refusal for an unreachable origin, another for a board push a held board lock deferred, and a third for any other cause.` and `// Dobby reads none of them as a failing pass of a run.`"
---

The diff makes the change the board entry asks for.
`boardengine` now types the deferred-push error, and the error reaches `passExitCode` intact through the catch-up's registration write.
`passExitCode` maps it to exit 83.
The dobby answers the first such exit of an entry by spawning the board sync and starting the task again on its next tick, with no notice.
A second such exit is a refused start with its notice.
Both findings are LOW.

### [LOW] BoardSynced outlives the retry it was set for

**Location:** `internal/dobbyengine/starts.go#firstPassExited`

**Issue:** `syncBoardForStart` sets `StartState.BoardSynced`.
Only a claimed pass, exit 0 or a changed entry fingerprint resets the record.
A retry that ends `PassExitDriverLive`, `PassExitCovered`, `PassExitOriginWait` or another refused exit leaves the flag set; `recordRefusal` keeps it too, since the fingerprint is unchanged.
A later deferred board push of the same entry is then a refused start with a notice, though no board sync was tried for it.
The board entry's goal is that the orch is mailed only when the retry that follows the sync fails again.

### [LOW] catchUpRefusal doc names two exit codes where there are now three

**Location:** `internal/battencli/catchup.go:31`

**Issue:** The type's doc says a pass exits with one code on this refusal for an unreachable origin and another for any other cause, and that Dobby reads neither as a failing pass.
`passExitCode` in `internal/battencli/drive.go` now has a third catch-up code, `PassExitBoardPushDeferred`, so the doc is stale.

## Rejected

- Merge danger `two-way` (handler): the diff adds the `omitempty` key `board_synced` to the dobby state record and adds exit code 83. Every reader goes through `internal/state` and tolerates the key, and a revert leaves no data that goes unread. A dobby running an older binary would read 83 as an unknown exit, but only until it re-executes. Revert is clean, so `two-way` holds, and the blast radius `dobby` covers what the diff can break.
- The dobby's own catch-up classes an `ErrPushDeferred` failure as a generic failure and posts its once-per-episode notice (raised as out of lens by code-affected-set): a continue pass that exits 83 reaches this path exactly as it did on exit 81 before the diff, and a first pass that exits 83 owes no catch-up. No regression, and outside the entry's scope.
- The retry may run while the original holder still holds the lock, using up the one retry (focus item 3): `SpawnSync` only guarantees that the pusher process started. The retry's own catch-up still pushes through `pushOwnerCommit`, with its one-second retry. If the lock is still held through both attempts, the second exit is a refused start with a notice, which is what the entry asks for when the retry fails again.
