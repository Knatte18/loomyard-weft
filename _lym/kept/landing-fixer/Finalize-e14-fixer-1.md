verdict: fixed

## Parent changes

## Fixes

- 45590da73 fixes `TestCLIForm_EveryCommand` in `cmd/lym`: the `lym gate test` Long text had grown to 2015 bytes, over the 2000-byte cap. The commit drops the line on the stderr summary's `wait` and `wall` figures, which `internal/gatecli/doc.go` already explains. The test passes in tier2.
