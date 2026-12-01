```yaml
lens: fix-consistency
outcome: reported
```

No findings.

- The guard in `cmd/lym/daemonwakeups_test.go` only forbids `time.NewTicker` and `time.Tick` outside its file list. The new `time.Sleep` in `internal/gateslot/priority.go:146` is bounded to 100 retries of 1 ms, so it trips nothing.
- The summary and the tests agree on the changes I could check. `**Door:**` now reads `one-way`, and the limits bullet and the test bullet both name the one integration test that drives the move, and nothing else. `TestChooseMachine`'s bullets don't list the two new rows, but "A holder that is no tier run frees now" in the design decisions already covers them.
- The fix keeps one lock-then-describe sequence in `queueTicket`, and `heldTickets` and `dropTicket` are unchanged, so no twin was left behind.

Tool calls (1 of 6):
1. `grep` of `cmd/lym/daemonwakeups_test.go` and a search for non-test `time.Sleep` in `internal/gateslot`. My context lacked the guard's rules, and I needed them to judge whether the new `time.Sleep` breaks a sibling invariant.
