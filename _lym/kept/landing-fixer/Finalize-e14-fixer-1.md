verdict: fixed

## Parent changes

## Fixes

- b408bc0a7 — `TestEnforcement/tree-scan` in `internal/lymcwd` failed because `docs/research/platform/area-access-probes/proxyprobe/main.go` calls `os.Getwd`. The commit adds that file to `enforcementAllowlist`, as the other `//go:build ignore` research probes are listed. The probe reads its working directory only to keep its module cache there and resolves no root. `TestEnforcement` now passes in tier 2.
