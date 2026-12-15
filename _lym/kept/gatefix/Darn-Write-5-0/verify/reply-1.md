Fixed: `TestCLIForm_EveryCommand` reported the `lym gate farm pair` Long text at 2352 bytes, over the 2000 cap.
I cut the Long text in `internal/gatecli/pair.go` to what the package doc doesn't already hold.
I moved the one uncovered note, about a missing toolchain in the anchor worktree, into `internal/gatecli/farmdoc.go`.

Checks after the fix:
- `lym gate test --gate darn-guards` passes.
- `lym gate test --gate darn-write` passes. `TestNextestJUnitContract` skipped on this machine because `cargo` is not on PATH, but it passed on the farm machine.
- `lym loom lint-comments --base cbe73df48f59cb2a7cb9e9cece875505d9f2e5b6` is clean.

Left: nothing. Both fixes are committed and the worktree is clean.
