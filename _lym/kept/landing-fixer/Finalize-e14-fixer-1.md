verdict: fixed

## Parent changes

## Fixes

- 8d7f4f704 fixes `TestEntryNumbers/batten` in `internal/loomrecipe`: the task's new `Close-Window` row between `Run-Shed` and `Land` moves `Land` from entry 7 to entry 8, so the expected numbering now reads `Run-Shed` 6, `Close-Window` 7, `Land` 8; the test passes in tier 2.
