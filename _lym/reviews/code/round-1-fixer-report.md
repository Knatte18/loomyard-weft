---
dispositions:
  - id: F1
    disposition: disputed
    ground: premise false
    rebuttal: "TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet has now run on the branch and passed, in the guard step of this round's `lym gate test --guards` calls, so a bullet saying it was not run would be false. No passing run of it existed in the review's inputs."
    evidence:
      - cmd/lym/filelength_test.go:104
      - cmd/lym/filelength_test.go:29
  - id: F2
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

# Fixer report, code round 1

## Changes

- **F2** (commit `44cf7f260`): `pushOwnerCommit` in `internal/boardengine/ownerset.go` starts the board pusher when the push fails with `context.Canceled` or `context.DeadlineExceeded`, then returns the same error as before.
  The deferred-claim branch and this one share a local `startBoardPusher`.
  `commitBoardWriteAndPush` reaches `pushOwnerCommit` directly (`internal/boardengine/registrysetter.go:193`), so the registration push is covered.
  No test was added: the commit is kept locally, so the case loses no data.
- **F4**: the blast radius in `_lym/landing/summary.md` is now `runs`.
- **F5** (commit `0dc24a8f1`): the doc comment in `internal/battencli/wire_seams_test.go` says what the test asserts.
- **Self-check**: two sentences in `_lym/landing/summary.md` say that the started pusher is held only by a hub-wide pause.

No test was added and no assertion changed, so there was nothing to red-check.
`lym loom validate-description` passes.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
  It noted that no `boardengine` integration test had run; that run is under `## Verification`.
- fix-proposal, LOW: the pusher F2 starts is not held by a pause of the run, only by a hub-wide one.
  Fixed with own change: the pusher start stays, since without it the commit is stranded, and the change description now states the limit.

## Verification

- `lym gate test --guards` passed for `./internal/boardengine` (after F2) and for `./internal/battencli` (after F5).
- `lym gate test --tier 1 ./internal/boardengine` ran 1406 tests with none failed, but exited 1 on a cost budget finding:
  4090 processes and git calls, where a baseline of 3259 allows 3910.8.
  This round added no test, so its changes are not the cause; I did not measure whether the branch's earlier commits are.
  The baseline was not raised and no test was cut.
  The gate's way forward is to cut the package's tests or run `lym gate baseline raise`; the parent decides which.

## Disputed

- F1, premise false: see the frontmatter.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
