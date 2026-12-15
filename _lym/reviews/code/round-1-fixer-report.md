---
dispositions:
  - id: F2
    disposition: fixed-differently
    reason: "The proposed uncommitted-files assertion was made as written, and a second assertion was added beside it: the commit subjects since the seed must include the board write message. The review left unverified whether the spawned pusher could commit first and mask a broken commit; it cannot, since spawnSync runs after commitBoardFiles, but the subject check holds either way."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

# Round 1 fixer-report

F1 is a `decision`-class finding held by the parent, so this report leaves it out.

## Changes

- F2, commit `05ef23b60`: in `internal/boardengine/statuspushed_integration_test.go`, the `AfterARunStatusWrite` row's `before` func now asserts after `SetRunStatus` that no board file is left uncommitted.
  It also asserts that the commit subjects since `f.seedHead` include `boardWriteCommitMessage`.
  Red-check: with the `b.commitBoardFiles()` call in `internal/boardengine/board.go` disabled, `lym gate test --tier 1 ./internal/boardengine -- -run TestBoard_DoneMarkLandsAfterEarlierWritesOnAMovedOrigin` ran and failed.
  The `AfterARunStatusWrite` row reported both assertions: eight uncommitted files and subjects `[""]`.
  The other row passed.
  The call was restored, and `git diff` was empty afterwards.
- F3, commit `5bc0c38e5`: `internal/fabriccore/doc.go`'s Bolt pull paragraph says the pull first commits the files a registered Bolt replayer claims, under the locks.
  It now skips a failed fetch, a board dirty with a file no replayer claims, and a diverged board.
- F4, commit `cf4b22b62`: `runCommit`'s doc in `internal/fabricengine/runners.go` names the board checkout case.
  It is written as two sentences, since the comment lint refused a one-line and a two-line form joined by a comma.

Before the commits, `lym gate test --guards` over `./internal/boardengine`, `./internal/fabriccore` and `./internal/fabricengine` passed at tier0 and tier1.
`lym loom lint-comments` passed.
The restored `board.go` was not re-run against the F2 test at tier1.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
