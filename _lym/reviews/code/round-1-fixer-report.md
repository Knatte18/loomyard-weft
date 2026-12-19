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
---

## Changes

Commit `e704babd2` (F1, F2, F3, F4):

- **F1, F3:** `run` reads HEAD again after the release gate passes and hands it to `writeRelease`.
  `signRelease` refuses a HEAD that left the commit with `errCheckoutMoved`, ahead of the stamp checks,
  and `run` prints that refusal and returns nil.
  The stamp-mismatch refusal no longer names a HEAD move.
  The `run` comment, `doc.go` and the change description follow.
- **F1's unverified premise:** not every move of the prime's HEAD is followed by a Land row's deploy.
  Finalize commits into the parent pair's own worktree (`internal/landingshed/finalize.go:4`),
  but an operator can also squash-merge there by hand (`internal/loomcli/finalize_queue_integration_test.go:292`).
  Such a move leaves the installed lym without a newer release until the next deploy, and the change description says so.
- **F2:** closed by the same HEAD check. The design bullet claiming the gate tests a superset is replaced.
- **F4:** the test is now `TestReadReleaseSource_TarsTheReleasePluginsTrackedFiles`.
  It asserts the commit, the plugin ref and the tar's single entry, with an untracked plugin file present to pin "tracked".
  The commit records a `Loosened-Check` line.

Red-checks, run with `--tier tier1` and then restored:

- With the HEAD check in `signRelease` disabled, the `TestSignRelease` rows `HeadMovedAfterTheStamp` and `HeadMovedBeforeTheStamp` failed.
- With the plugin source path set to `.claude-plugin`, `TestReadReleaseSource_TarsTheReleasePluginsTrackedFiles` failed.

No test reaches `run`'s wiring of the second HEAD read or its `errCheckoutMoved` branch.

Commit `0c5b8d751` holds the self-check's fixes.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, `docs/overview.md` and `docs/gate-farm.md` omit the no-release success: fixed.
- fix-proposal, MEDIUM, a build or gate failure on a moved HEAD still fails the deploy: fixed,
  by narrowing `doc.go` and the change description to a passing build and gate.
  The failure stays loud on purpose, so a failed release gate is never turned into success.
- fix-proposal, LOW, an unchanged HEAD does not cover uncommitted merge state: fixed, by narrowing the `run` comment.
  A merge written and rolled back during `go build` is still not detected.
- fix-proposal, LOW, the text promised that a deploy of the newer commit follows: fixed,
  in the refusal text, `doc.go` and the change description.

The consistency fork also remarked, outside its lens and with no severity, that the moved-HEAD exit skips `startListeners`.
It is left as F1's fix words it (`return nil`), like the other outcomes that write no release.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
