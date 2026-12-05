verdict: fixed

## Parent changes

## Fixes

- b408bc0a7 — `TestEnforcement/tree-scan` in `internal/lymcwd` failed because `docs/research/platform/area-access-probes/proxyprobe/main.go` calls `os.Getwd`. The commit adds that file to `enforcementAllowlist`, as the other `//go:build ignore` research probes are listed. The probe reads its working directory only to keep its module cache there and resolves no root.
- 369b46e9f — `TestConfigOverRealHub` in `internal/configcli` failed in either of two subtests that assert the Bolt checkout's HEAD touches only `_lym/events/hub-events.jsonl`. Since `main` brought in digest rendering (0aed03fdf), an event append also commits `digest.md` whenever its rendering changes, and its header stamps the newest event to the second, so the outcome depends on timing. The landing run failed the machine-layer subtest; a rerun failed the hub-wide `--set` subtest instead. Both assertions now accept the record alone or the record with `digest.md`, and the commit carries one `Loosened-Check` trailer per assertion. The `internal/configcli` package passes in tier 2, 192 of 192.
