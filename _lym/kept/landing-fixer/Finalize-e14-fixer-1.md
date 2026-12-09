verdict: fixed

## Parent changes

## Fixes

- 1bd6b1adc — `TestCLIForm_EveryCommand` failed because `lym gate report`'s Long help was 2107 bytes, over the 2000-byte cap; the sentence listing a fixer row's fields moved from the help into `internal/gatecli/doc.go`'s Report section, bringing the help under the cap while keeping its origin-fetch sentence. The test passes in tier 2.
