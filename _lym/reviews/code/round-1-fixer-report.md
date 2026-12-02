---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

# Fixer-report, round 1

## Changes

- F1 (`2a7598831`): `broadflows_test.go:185`, the OriginUnreachable subtest now expects `wantArchiveTag(slug, recordsTip)`.
  The review named line 348; the line sits at 185.
  Red-checked `TestRemove_ArchivesTheRecordsTipAndTearsThePairDown`: with `fabriclayout.ArchiveTagName` joining slug and SHA by `-` instead of `/`, `OriginUnreachable`, `WithRemote` and the parent failed under `lym gate test --tier 1`.
  The format was restored and `git diff` is empty.
- F2: `_lym/landing/summary.md`, `**Blast radius:**` now reads `git`. `lym loom validate-description` answers `ok`. No commit, since the file lies under `_lym`.
- F3 (`e0acf6f7a`): `merge.go`, the `lockWaitHook` doc comment drops the lock list and names the group.

Gate: tier0 for `./internal/fabricengine` passed, and the changed test passed in tier 1.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings. Its report notes the same `fabriclayout.ArchiveTagName` pattern in other test files outside this diff and outside F1's location; left as is.

## Disputed

None.

## Deferred

None.

## Rulings

None.
