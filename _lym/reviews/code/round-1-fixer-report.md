---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: The proposed one-line header exceeds the comment line-length limit that the comment lint enforces, so the header is two sentences with the same content.
---

## Changes

- F1 (commit `2ba96a91b`):
  - In the beamcli tests (`create`, `deps` at three sites, `land`, `rootdrive`, `status`, and `landingHub` in `dobbydeps`), the hub copy now comes before `boardkit.InstallReplay(t)`.
  - In `TestPush_BoardReplay` and `TestReconcileOrigin_OwnedElsewhere`, the parent's install is deleted.
  - Each subtest that copies a hub installs right after its copy.
  - Nested subtests share their parent subtest's hub and its install.
  - No assertion changed, so no red-check applies.
- F2 (commit `efc51790d`): the battencli template header now reads "starts with its pairs made."
- F3 (commit `e98c09500`): the beamcli `export_test.go` header names the hub-template registrations and the creel daemon helper, in two sentences.
- Gate: `lym gate test --guards` over `internal/beamcli`, `internal/battencli` and `internal/boardengine` passed with 0 failures.
  `lym loom lint-comments` and `go vet ./internal/beamcli` passed.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
