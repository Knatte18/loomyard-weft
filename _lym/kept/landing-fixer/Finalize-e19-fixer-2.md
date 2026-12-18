verdict: fixed

## Parent changes

## Fixes

No commit: the failure needs no code change.
The landing gate's only failure was `internal/hardencli` in tier2 on the farm machine septim, reported as `[build failed]` outside any test.
The crash is `fatal error: found pointer to free object` inside the `go vet` process (`cmd/vet` → `unitchecker`) that `go test` runs while building the package:
heap corruption in a Go toolchain process on that machine, not in repository code.
The branch's only change to `internal/hardencli` is the TestMain import swap from `tmuxkit.Main` to `testmain.Main`.
Re-running `lym gate test --tier 2 ./internal/hardencli` on this machine passed: 8 discovered, 8 passed, 0 failed.
Every other package in the landing gate's log passed.
