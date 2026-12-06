verdict: fixed

## Parent changes

## Fixes

- 216aad232 — `TestCLIForm_EveryCommand` failed because `lym gate farm pair`'s Long help was 2203 bytes against the 2000-byte cap; the setup-script, listener and start-order sentences in `internal/gatecli/pair.go` are now shorter, the full detail stays in the package doc in `internal/gatecli/farmdoc.go`, and the test passes in tier 2 (22 passed, 0 failed).
