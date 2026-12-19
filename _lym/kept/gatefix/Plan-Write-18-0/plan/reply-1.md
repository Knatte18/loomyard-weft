Fixed, in `_lym/plan/06-reedengine-tier2-rig.md`:

- `test-tier-unstated/6-reedengine-tier2-rig` for `internal/reedengine/realtmux_pty_linux_test.go`: added an Intent line stating it is untagged (support only).
- `test-tier-unstated/6-reedengine-tier2-rig` for `internal/reedengine/realtmux_pty_other_test.go`: the same.

Left: the `create-new-unit` findings, which are informational and do not block.

`lym loom validate-plan --lens-review` answers `ok: true`, with only those informational findings.
