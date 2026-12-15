Fixed: `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`, which found `internal/gatecli/run.go` at 1002 lines.
I moved `originSlug` and `holdsParentLock` into a new `internal/gatecli/runparentlock.go` and dropped the three imports `run.go` no longer needs.
The behaviour is unchanged, and `run.go` is now 970 lines.
The fix is committed as `fix: split run.go under the file-length cap`.

`lym gate test --gate darn-guards` now passes.
`lym gate test --gate darn-write` also passes, with no failures.

Left: nothing.
That gate call reported one skip it does not count as a pass: `TestNextestJUnitContract` skips because `cargo` is not on PATH on this machine.
It is unrelated to this fix.
