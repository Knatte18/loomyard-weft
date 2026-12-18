verdict: fixed

## Parent changes

## Fixes

- 389ce1b2d — `TestCLIForm_EveryCommand` failed because the `lym gate test` Long help was 2040 bytes against the 2000-byte cap after the merge from main; shortened the own-scope embedded-file clause and the merge-base phrase in `internal/gatecli/cli.go`, whose package doc keeps the full embedded-file scope text. The test passes in tier 2.
