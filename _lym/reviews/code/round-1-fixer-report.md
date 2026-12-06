---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

- F1 (commit 980dbef56): `startFarmProcess` in `internal/testkit/lymbin/farm_linux.go` keeps the user-namespace clause in its start failure only when `attributes.Cloneflags` has `syscall.CLONE_NEWUSER` set.
  Otherwise it calls `tb.Fatalf("lymbin: start %v: %v", argv, err)`.
  `StartFarm`'s message is unchanged.
- F2 (commit 296829bd4): the package doc of `internal/testkit/lymbin/lymbin.go` now names both starts in its exemption bound, matching `pattern/PATTERN-test-isolation.md`.

No test was added or changed, so no red-check applied.
`go vet ./internal/testkit/lymbin` and `lym loom lint-comments` passed for both commits.

## Self-check

All four forks returned a report and found nothing:

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
