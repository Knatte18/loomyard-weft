## Fixed

`internal/cliwire.TestDeriveCallerSet_CliwireOnly`: `launchScriptDir` in `internal/reedengine/panebin.go` called `standalonestate.Derive` only for the anchor's hash.
It now calls a new `standalonestate.Hash8`, which returns that hash alone; `derive` computes its hash through the same code, so the directory names are unchanged.
The guard and its allowlist are unchanged.

For review: `Hash8` is a new exported function.
The sole-wiring rule keeps state-directory derivation in `internal/cliwire`, and `reedengine` derives none.

`lym gate test --gate darn-write` passes with no failures, `lym loom lint-comments` is clean, and the fix is committed.

## Left

Nothing.
