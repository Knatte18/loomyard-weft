# Cold gate fix

Fixed `TestCLIForm_EveryCommand`: the `lym gate report` help text was over the `Long` byte cap.
I removed its sentence on `skipped_rerun_tests` and `skipped_rerun_binaries`;
the `Report` section of the package doc in `internal/gatecli/doc.go` already states the same.
The fix is committed.

`lym gate test --gate darn-guards` and `lym gate test --gate darn-write` passed, and the comment lint reports nothing.
`darn-write` skipped `TestNextestJUnitContract` because `cargo` is not on this machine's PATH.

Nothing left unfixed.
