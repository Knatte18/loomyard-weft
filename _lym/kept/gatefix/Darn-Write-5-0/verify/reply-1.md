# Gate fixer reply

## Fixed

- `internal/configcli.TestConfigOverRealHub/a_local_set_in_a_task_worktree_is_refused_until_its_run_is_past_Seed-Child`:
  the test seeded its board task without a type label, which the board refuses.
  The seed now carries the label `bug`; no assertion changed.

`lym gate test --tier 1 ./internal/configcli` and `lym gate test --gate darn-write` both exit 0.
The fix is committed as `fix: give the seeded board task of the config hub test a type label`.

## Left

None.
