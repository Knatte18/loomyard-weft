---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

Both changes are comment-only, so no test was added or changed and nothing needed a red check.

- F1: the doc comments of `probeScript` (`internal/tenting/writeprobe.go`) and `Confinement.Check` (`internal/tenting/tenting.go`)
  now say a check killed mid-test can leave the owner bits added on the path or on the whole batch under test,
  and that such a batch can be many loose objects of a guarded git object store.
  The script is unchanged.
- F2: the `Confinement.Check` doc comment now says a read-only loose object costs one open
  and two mode changes within a batch's chmod runs.
- From the self-check: the `probeScript` doc comment's per-entry cost sentence now names those mode changes too.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW (`probeScript` doc still gave the per-entry cost as one open): fixed.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
