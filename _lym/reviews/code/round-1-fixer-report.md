---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: The markers are skipped while the directory is walked, not dropped from the `DiskTree` result as proposed, because a marker that goes away between the listing and its read makes `DiskTree` fail with a not-exist error, which reads as a missing plugin directory. `.orphaned_at` is verified as a name in the installed Claude Code 2.1.346 binary.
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
    disposition: fixed-differently
    reason: Taking the start lock once around the read, the end and the start, as proposed, makes `replace-listener` queue behind a start that waits on an active run, which its help says it never does. The verb now decides once without the lock and returns there for nothing or leave. For a start it waits for the lock at most the listener start bound, answers leave past it, and decides again under the lock before ending or starting.
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
---

## What changed

- F1: `internal/lymrelease` leaves `.in_use/` and `.orphaned_at` out of the installed plugin tree without reading them; the package doc says so. New `TestHolds` row `MarkersOfClaudeCode`.
- F2: `signRelease` refuses when the installed lym's VCS stamp differs from the signed commit. Two new `TestSignRelease` rows.
- F3: `RunProbe` answers `ErrProbeInterrupted` for `EAGAIN`, `ENOMEM`, `EMFILE` and `ENFILE`. `GOOS=windows go build ./internal/lymrelease` passes.
- F4: extraction writes 0o755 or 0o644 from the header's owner execute bit.
- F5: `farmwire.MaxReleasePartBytes` (512 MiB) caps each fetched part.
- F6, F7, F8: the listener hashes its binary beside the binary watch; the replacing start ends and starts under the start lock; the probe is bounded by `Machine.ProbeBound`.
- F9: the dev-build cause is `lymrelease.DevBuildCause`.
- F10: no static link flags or build tags on macOS; `tools/deploy/doc.go` says so. The macOS link failure was not reproduced, and no macOS build was run.
- F11: the stalled-fetch row waits for its own next fetch through `offerUntilFetched`, which the other-key row shares. It no longer asserts that the abandoned fetch removes its spool; a `Loosened-Check` trailer records that.
- F12, F13: the package tree line and the credential directory comment.

No new test covers F3, F4, F5 or the bounded lock wait of F7.

Red-checks, each seen failing with its code broken:

- `TestHolds/MarkersOfClaudeCode`, before the fix: `Holds() = false; want true`.
- `TestSignRelease/LymStampedWithAnotherCommit` and `/LymWithNoStamp`, before the refusal: `error = <nil>`.
- `TestBuildCommand_ProductionLymLinksStatically/ProductionLym`, with the link flags removed: argv lacks `-linkmode external -extldflags -static`.
- The stalled-fetch row, with `ReleaseFetchBound` ignoring the option: `the offer drew no fetch`.
- The other-key row, with the fetched serial off by one: `the listener asked for release 7; want the trusted release 8`.

`TestFarmListenerLifeCycle` (tier1) passes on the final replacing start.

## Self-check

- fix-code-consistency, LOW: `tools/deploy/doc.go` still said every production lym links statically. Fixed.
- fix-code-consistency, unchecked set of F11 (`install_test.go` reads the run directory): not a finding, it asserts only that a named file is absent, which no sibling creates.
- fix-code-correctness, MEDIUM: `replace-listener` could wait on an active run. Fixed, merged with the fix-proposal finding.
- fix-code-correctness, LOW: the markers were read before being dropped. Fixed.
- fix-code-correctness, LOW: the F11 commit removed an assertion without a `Loosened-Check` trailer. Fixed by a later empty commit; the assertion stays removed, as the review asked.
- fix-proposal, BLOCKING: `replace-listener` could wait on an active run. Fixed.

## Disputed

## Deferred

## Rulings
