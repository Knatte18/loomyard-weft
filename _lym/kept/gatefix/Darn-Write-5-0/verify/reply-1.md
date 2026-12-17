Fixed the three `internal/runproc` `TestEnd` failures in the report:

- `a_recorded_leader_ends_with_one_group_signal`
- `a_spared_role_is_left_alone_with_the_processes_below_it`
- `the_caller_and_an_ancestor_of_it_are_not_signalled`

Cause: the test read the end notices after the end had returned.
By then a later pass had listed the owner and pruned each dead record with its notice.
The product code is unchanged.
`end_test.go` now reads the notices at the first signal, or after the end when none is sent.
The expected pids, caller and time are the same as before.

`lym gate test --gate darn-write` passed after the test fix.
A later commit rewraps one test comment for `lym loom lint-comments`, which passes; `./internal/runproc` passed again after it.

Nothing left unfixed.
