---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Three departures from the proposed fix. No sync.Mutex: quarry v0.7.0 starts no goroutine in its non-test code (a grep for go statements found none), so the runner is never called concurrently. The kept field is read directly, with no accessor, since it is in the same package. A *gitexec.GitError with an exit code below 0 or above 128 is kept too, since a signal-ended git returns one although git rejected nothing."
  - id: F2
    disposition: fixed
---

# Fixer report, code round 1

## What changed

- **F1**, `internal/planglyph/repo.go`: a `quarryGit` runner, built per open by `openRepoWithGit`, keeps the first failure that is not git's rejection of the call.
  `openRepo` delegates to it, and `quarry.Open` itself runs no git, so no failure is lost at the open.
- **F1**, `Delta` and `EncloseAt`: each returns the kept failure with `%w`, outside `ErrQuarryUnavailable`, before looking at quarry's own answer.
  Their doc comments say so.
- **F1**, `Delta` no longer calls the floor check: the kept failure carries the floor error.
- **F1**, new test `TestGitThatGivesNoAnswerIsNoQuarryOutage` in `internal/planglyph/delta_integration_test.go`.
  A stand-in `git` on `PATH` removes or kills itself partway through a query, with no stand-in for `gitexec`.
- **F2**: `CheckFloor` had no caller left outside `gitexec`, so it is now `checkFloor`, and the sentence about it is gone from its doc comment and from `internal/gitexec/doc.go`.
  `TestCheckFloor` reaches it through `CheckFloorForTest` in `export_test.go`, with the same assertions.
- The change description says the same.

## Red checks

- With the line that keeps the failure removed, the `Delta` row whose git is gone failed with `Delta error = <nil>`, the silent loss of F1.
  The `EncloseAt` row failed with an error wrapped in `ErrQuarryUnavailable`.
- With the exit-code condition removed, the `Delta` row whose git is killed failed with `error = <nil>`, and the other rows passed.
- Not covered by a test: the 128-plus-signal form of a kill under tenter's freeze verb, which does not run under `go test`.

## Self-check

- fix-code-correctness, LOW (a signal-ended git counts as a rejection): fixed.
- fix-proposal, MEDIUM (the same case): fixed, merged with the line above.
- fix-code-consistency, MEDIUM (`openRepo`'s doc still claimed the `quarry.Open` call): fixed.

## Disputed

## Deferred

## Rulings
