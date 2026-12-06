No findings.

- F2: `maskSize` is used at `namespace_linux.go:63` (masks) and `:137` (owned copy), and the new comment covers both. Nothing else in `internal` or `cmd` uses it or a literal `size=256m`.
- F3: the two `continue` statements in the `coverWithOwnedCopy` loop (lines 128 and 133) both log now. Line 60 skips a missing mask path and line 280 is in `reapUntil`; neither is an owned-copy skip. The skip for a missing `dir` in `coverWithOwnedCopy` is a `return nil` and is intended.
- F1: not checked as a set. It is one assertion on one symbol, and the fixer's red-check already showed it fails with the entry removed.

Tool calls:
1. One `grep` for `maskSize` and `size=256m` across `internal` and `cmd`, plus `continue` in `namespace_linux.go`. My context did not hold the repository-wide uses or the line numbers after the edit.

I created no throwaway repositories.
