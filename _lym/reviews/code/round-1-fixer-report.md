---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

## Changes

- F1, F3 (commit `6405d801e`): in `internal/testkit/lymbin/farm_linux.go`, `subordinateRanges` now looks both `/etc/subuid` and `/etc/subgid` up by `account.Uid` or the login name; the grant table's `owner` field is gone.
  The `StartRootFarm` doc now says the run user's id is the highest id that both the uid and the gid map hold.
- F2: `_lym/landing/summary.md` now reads `**Blast radius:** farm`.
  A self-check fork found the twin of F3's wording at line 16 of the same file, and I changed it to match the code's doc.
  `lym loom validate-description` accepted the file after each edit.
- The description edits live under `_lym`, so they are not in a commit.
- No test was added or changed, so no red-check applies.
- `go vet ./internal/testkit/lymbin` and `lym loom lint-comments` passed.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: LOW, `_lym/landing/summary.md:16` still said "highest mapped id"; fixed as proposed.
- fix-proposal: no findings.
- fix-affected-set: LOW, the same line as fix-consistency's finding (duplicate); fixed as proposed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
