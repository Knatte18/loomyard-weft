---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Carried out as proposed: ParentOfRecorded is folded back into ParentOf, and DobbyParents.Of reads ReadOriginFor and then ParentOf. Beyond that, Of reads the origin record a second time after ParentOf and keeps the answer for good only when both reads find the record. With the proposal's single read before ParentOf, a pair torn down between the two reads had ParentOf fall to the board answer, and Of cached that answer in c.known for good, since ForgetBoardAnswers never drops it (fix-proposal lens)."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "A driver-live first pass with no status file records no refusal and mails no notice, as proposed. But it is not put in the covered pass's empty case: it backs off its next start through nextStartTry. With no backoff, startReady spawned a new first pass on every tick for as long as the other driver had not written the run's status (internal/dobbyengine/starts.go startReady: nothing checks a released task's driver lock before it spawns), and each spawn logged a start and recorded a run-start event."
  - id: F4
    disposition: fixed
---

# Round 1 fixer-report

## Changes

- **F1**, `a34df2c9a` and `6755d01e4`, fixed differently.
  `internal/hubgeom/parentof.go`: the body of `ParentOfRecorded` is back in `ParentOf`, and `ParentOfRecorded` is gone.
  `internal/battencli/dobbyreads.go` `DobbyParents.Of` reads `fabricengine.ReadOriginFor`, then `hubgeom.ParentOf`, then `ReadOriginFor` again.
  It keeps the answer in `known` only when both reads found the record, and otherwise in `boardDecided`.
  A read error is returned uncached and wrapped with `%w`, so the `lymcwd.ErrInvalidAnchor` checks of the callers still match.
  The `DobbyParents` doc comment now says this.
  The second read came from the self-check; the reason is in the frontmatter.
  `TestDobbyParents_ReadsABoardDecidedParentAgainOnceForgotten` passes.
- **F2**, `4f1d11b80`, fixed.
  `TestHubDobbyDeps_RunSettingsReadTheBoardOncePerTick` now writes a released task `m` on the board.
  It asserts that `deps.Tasks()` gives `m` the prime's worktree name as parent.
  Then it rewrites the board with `m` under beam `b`, asserts the prime's name again before `deps.TickStarts()`, and asserts `b` after it.
  I first read `DobbyTasks`: a released task gets its `Parent` through `readTaskPlacement`, and `""` becomes the prime's worktree name.
  Red-check: I removed `parents.ForgetBoardAnswers()` from `TickStarts` in `internal/beamcli/dobbydeps.go`, and the test failed in tier 1:
  `Tasks() parent of m moved under b in the next tick = "warp-bare"; want b`.
  After the restore, `git diff` was empty.
- **F3**, `3c8b4cf7a` and `a00715d35`, fixed differently.
  `internal/dobbyengine/starts.go` `firstPassExited` has a `PassExitDriverLive` case.
  That case records no refusal and posts no notice, and it backs off the next start, resetting the record when the entry's fingerprint changed.
  The doc comment says so.
  In `TestStartReady_RefusalsAndBackoff`, the covered first-pass subtest is now a table with two rows.
  `CoveredStartsAgainAtOnce` expects no notice, an immediate second start and no backoff.
  `DriverLiveBacksOff` expects no notice, no second start and a pending backoff; both rows expect no refusal.
  Red-check 1: with the new case reverted to the covered case alone, the row failed:
  `notices, passes = 1, 1` and the start record held the refusal `"refused"`.
  Red-check 2: with the backoff line removed, the row failed:
  `notices, passes = 0, 2; want no notice and 1 passes` and `start record = {NextTry:0001-01-01 ...}; want no refusal and a pending backoff true`.
  After each restore, `git diff` was empty.
- **F4**, `5120b4ba7`, fixed.
  The dobby paragraph at `docs/overview.md:955` now also says that a stop of batten's own is told only once its live batten driver lets go of the run, unless a pause or a cancel covers it.
  That matches `driverSettles` in `internal/dobbyengine/runwatch.go`.
- **Change description**: from the self-check, I updated `_lym/landing/summary.md`.
  It no longer names `ParentOfRecorded` and describes the two origin-record reads.
  It names `firstPassExited`'s handling of exit 82, and lists both new tests.
  `lym loom validate-description` passes.

Every package I changed passed `lym gate test` in tier 0, and the F2 test passed in tier 1.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, MEDIUM: `_lym/landing/summary.md` still named the removed `ParentOfRecorded`. Fixed: rewrote the bullet.
- fix-consistency, LOW: `_lym/landing/summary.md` did not mention `firstPassExited`'s handling of exit 82, and its Tests section listed neither new test. Fixed: added both.
- fix-proposal, LOW: under F3, a driver-live first pass spawned again on every tick while the other driver had not yet written its status. Fixed: the start backs off without a refusal or notice (`a00715d35`), and the test row pins the backoff.
- fix-proposal, LOW: under F1, a record that disappears between the two reads left a board answer cached for good. Fixed: `Of` reads the record again after `ParentOf` and keeps the answer for good only when both reads find it (`6755d01e4`).
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
