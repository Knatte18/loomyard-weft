Fixed: `TestCLIForm_EveryCommand` failed because `lym shuttle run`'s Long help was 2347 bytes against a cap of 2000.
I shortened the help text in `internal/shuttlecli/run.go`.
The `--skill` paragraph is now two sentences.
I also dropped the `--anchor hidden` rationale and the API-error death sentence.
The dropped detail now sits in the header comment of `internal/shuttlecli/cli.go`.
No flag behaviour changed.

Checks:
- `lym gate test --gate darn-guards` passes.
- `lym gate test --gate darn-write` passes.
- `lym loom lint-comments --base 1cf49012a2a5be77e8703adbb8826edc5051caa2` is clean.

Left: nothing.
The worktree is clean and both fixes are committed.
