Fixed `TestCLIForm_EveryCommand`: `lym heddle set` had a Long text of 2702 bytes against the 2000-byte cap.
I shortened the Long text in `internal/heddlecli/verbs.go` and cut the `lym heddle set lym-batching` example.
The cut detail is already in `internal/heddlecli/doc.go`.
`lym gate test --gate darn-write` now passes: tier1 4014 passed, 0 failed, and the guard tier0 136 passed.
Nothing was left unfixed.
