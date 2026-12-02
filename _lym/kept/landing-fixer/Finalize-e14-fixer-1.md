verdict: fixed

## Parent changes

## Fixes

- 207eda856 — `TestCLIForm_EveryCommand` failed because the `lym gate report` Long text was 2122 bytes, over the 2000-byte cap. The sentence on reading fixer records at each archive tag and records branch, and counting a fixer kept at several of them once, moved into the `# Report` section of `internal/gatecli/doc.go`. This brings the Long text to 1972 bytes. `TestCLIForm_EveryCommand` passes in tier2, and `./internal/gatecli` passes in tier0.
