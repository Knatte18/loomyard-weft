---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

Commit `4f1747dac` covers both findings, since both change `_lym/landing/summary.md`.

- F1: `readHubBaseFile` in `internal/configsync/configsync.go` takes a `seedDefaults bool`, passed `opts.SeedDefaults` from its one caller.
  It returns the board file's state right after computing `absent` when `!m.HubWide && absent && !seedDefaults`, the condition `decideHubBaseFile` returns early on,
  so neither the prime's copy nor the template base is read for an absent per-worktree file without `SeedDefaults`.
  Its doc comment names the rule.
  The summary's Design decisions bullet about the unreadable `models.template-base` is removed, and the remaining bullet no longer claims every seed-only module's base is read.
- F2: the summary's CPU-profile paragraph is deleted, and so is the 82% claim in its opening, which had the same fault.
  The `lym gate test` table stays.

Checks: `go vet ./internal/configsync` clean, `lym gate test ./internal/configsync` at tier0 117 passed and 0 failed, `lym loom validate-description` ok.
`lym loom lint-comments` reported ok.
No test was added or changed, so no red-check applies.
`_lym/landing/summary.md` is not part of the repository commit.

## Self-check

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
