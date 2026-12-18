verdict: fixed

## Parent changes

## Fixes

- `70ede9b41` fixes `TestGateCallSource` in `internal/loomcli`. The template's `code-burler-fix` line now ends in `lints: [comments]`, so the exact-line replacement in the `gateConfigWithTwoTiers` test helper matched nothing and left the key on tier0 alone. The test's later edit, from `[0, 1]` to `[0, 7]`, then found no line to change. The helper now replaces only the `{tiers: [0],` prefix of the line, so the key lists both tiers again. All of `./internal/loomcli` passes in tier2: 2089 passed, 0 failed.
