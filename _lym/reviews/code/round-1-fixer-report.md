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
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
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

# Fixer report, round 1

## Changes

- F1: `ScoperGo`, `ScoperNone` and `ScoperDotnet` in `internal/gateslot/config.go`; the `trims` row is keyed by `gateslot.ScoperGo`.
  Beyond the sites the review names, the other `cfg.Scoper` comparisons in `internal/gatecli` and `internal/beamcli` use the constants too, so no comparison keeps a literal.
  The config validation reads the keys of `scoperRedFirstMode`.
- F2: the change description's blast radius is `machine`, with the sentence on what the diff reaches.
- F3: `TestTrim/HostWithoutTheGoCommandIsSkipped`, run before the trimming subtest.
- F4: an applied `sweepRunLog` returns only the paths that are gone; `SweepRunLog`'s doc and `TestSweepRunLog` follow.
- F5: the go row reports `GOCACHE=off` as skipped; `TestTrim/DisabledGoCacheIsSkipped`.
- F6: the cutoff is widened by `goMtimeRefreshInterval`; the docs and the seeded ages follow.
  The kept row moved from 23h to 24h30m, so the test fails without the widening.
- F7: directory entries (cached executables) are trimmed and counted; two seeded rows in `TestTrimGoCache`.
- F8: the cleanup test reads `skipped` as a string.
- F9: the error text names entries or subdirectories; a failed-removal test.
- F10: the test's size cap is 20 bytes.
- F11: the change description no longer names the follow-up.
- F12: the package doc states the window beside a running build.
- F13: one description column in the help's segment table.

The change description also records the new skip, entry and list behaviour and the added tests.
`lym loom validate-description` passes.

Verification: `lym gate test --tier 0 --tier 1` over `internal/buildcache`, `internal/gateslot`, `internal/cleanupcli`, `internal/gatecli`, `internal/beamcli` and `cmd/lym` passed before the self-check.
After the self-check fixes, tier 0 passed over `internal/buildcache` and `internal/gateslot`, the packages whose tests or comments they touch.

The round's gate then refused a wrapped comment on `TestSweepRunLog` before running any test.
The comment is now one sentence per line, in its own commit; the change is to that comment alone.

## Self-check

- fix-code-correctness, MEDIUM (permission tests have no root or Windows skip): fixed as proposed.
- fix-proposal, MEDIUM (the same missing skip): fixed as proposed, merged with the above.
- fix-proposal, LOW ("that share" is ambiguous): fixed differently, as "those untrimmed builds" rather than a wording that pins the 9% figure a second time.
- fix-consistency, LOW (`scoperRedFirstMode` comment is stale): fixed.
- fix-consistency, LOW (`gotrim_test.go` header says files): fixed.
- fix-affected-set, LOW (the change description still names "the entry"): fixed.
- fix-affected-set, LOW (the unlistable subdirectory is untested): fixed as proposed, with a `0o000` row.
- fix-affected-set, LOW (the sweep's listing failure is untested): fixed, by sweeping a path that is a file.

## Disputed

## Deferred

## Rulings
