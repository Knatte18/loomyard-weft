Fixed: `TestCLIForm_EveryCommand` failed because the `lym orch status` Long text was 2141 bytes against the 2000 cap.
I shortened the paragraph about `watcher_soft_threshold_tokens` and `watcher_threshold_tokens` in `internal/orchcli/status.go`.
It is committed as `fix: shorten the orch status help below the Long byte cap`.
`lym gate test --gate darn-write` now passes: tier1 ran 1298 passed and 0 failed, and the tier0 vet and guard runs also passed.

Nothing left unfixed.
