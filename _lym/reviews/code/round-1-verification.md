---
round: 1
entries:
  - key: bolt-checkout-refused-on-subdirectory-hub
    status: closed
    finding: F1
    reason: "4874ecea6: madeWorktreeAnchorRel (internal/lymcwd/lymcwd.go) returns . for BoltDirName before the prime check and its doc comment says so; the added test goes through NamedWorktreeForWrite, which reaches the same function"
  - key: half-created-pair-never-resolves
    status: closed
    finding: F2
    reason: "4874ecea6 and a7107109a: CodeWorktrees skips with a warning, PairCompleteAt and taskWorktreeComplete report incomplete, and leftoverPairs, the bench-pair loop and taskLocation use lymcwd.ResolveForCleanup, keyed on ErrRecordsSiblingMissing; a new fabriccli test covers it"
---
