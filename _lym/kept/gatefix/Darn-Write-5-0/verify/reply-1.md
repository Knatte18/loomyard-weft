Fixed, in one commit (`fix: dobbyengine test expects the piecer config defaults and the agentname import`):

- `TestToldGeometryInvariant_AllowlistOnly`: `piecer.go` imports `internal/agentname`; added it to `dobbyengineAllowedImports` in `seam_enforcement_test.go`.
- `TestLoadConfig` subtests: `defaultsWith` in `config_test.go` lacked the template's `piecer: haiku` and `piecer_timeout_min: 10`; added both to the expected defaults.

`lym gate test --gate darn-write` now passes: tier1 2479 passed, tier0 guard 107 passed. Nothing left unfixed; the worktree is clean.
