# Let a run session set a task's profile on a sandbox hub

A run session that files tasks on a sandbox hub could not give them a run profile.
`upsert` refused every `profile` change from a session whose strand name carries a task slug,
so each trial task ran on the recipe's default profile until someone else set it.

Now a run session may change an entry's `profile` alone on a hub that its own hub lists in `creel.sandbox_hubs`.
This works on create and on a later upsert, and `""` still clears the profile.
On its own hub, and on any hub its hub does not list, the run session is refused as before.
A profile that has a block setting `beam.autonomy` stays refused to a run session on every hub,
because that key decides which of the run's steps go to the operator.
The new refusal names the profile, the recipe block that sets the key, and the way forward.

## Design decisions

- The check reuses the sandbox permit the board's task-creation guard already reads, through a new `Board.SandboxOwnerRun`,
  so the profile write and task creation share one answer for whether a hub is a sandbox.
  Adding the hook through the board, not through the board CLI's command setup, keeps `internal/boardcli/cli.go` within its file-length limit.
- Only a change of the profile alone is admitted.
  A payload that also changes `run_settings` or `account` gets the existing refusal, since the requirement covers the profile only.
- A profile is refused when any of its recipe blocks sets `beam.autonomy`, not only the block of the task's recipe.
  The task's recipe can change after the profile is set.
- The admission applies to run sessions whose role is not an orch.
  A beam orch's rules are unchanged.
- When the sandbox permit cannot be read, for example because the owning hub's `creel.yaml` does not parse,
  the write is refused with the usual refusal and the cause added.

## To check by hand

The new `TestCLI/RunSettings` subtest sets up a sandbox owner hub in the machine record of hubs and drives `upsert` end to end.
No trial on a real pair of hubs was run.

## Merge danger

**Door:** two-way
**Blast radius:** board
