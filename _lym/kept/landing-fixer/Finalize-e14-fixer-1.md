verdict: fixed

## Parent changes

## Fixes

- b654a52ad — `TestCLIForm_EveryCommand` failed because the `lym gate report` Long help was 2020 bytes, over the 2000-byte cap; the row-fields sentence in `internal/gatecli/report.go` drops its repeated articles, bringing the help to 1997 bytes, and the test passes on tier 2.
