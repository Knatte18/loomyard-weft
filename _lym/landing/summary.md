# gatecli: keep a plain worktree's tier runs off the farm

A tier run called from a plain git worktree of a hub's repository could be placed on the farm.
`runTest` already starts no farm listener there, but `farmBar` had no case for a plain worktree.
With a listener another call had started, the call could lease the farm and ship the plain worktree's tree.
A plain worktree's tier runs are meant to stay on this machine.

`farmBar` in `internal/gatecli/farmroute.go` now returns a reason for a plain worktree, and the tier runs on this machine.
The reason is reported as the farm bar's reason is for the other cases, and it holds even when the call's `--host` names the farm.

## Design decisions

- `execution` gains a `plain` field, set in `runTest` from `plainRoot != ""`, so `farmBar` reads it like the other call properties.
- The new case sits after the checks on a local host, an `-overlay` flag and a temp checkout, and before the pool check and those after it,
  among them the `--host` override of a tier's `farm: false`.
- The listener condition in `runTest` is unchanged; its comment now states the rule it enforces instead of the farm's shipping behaviour.
- `doc.go` lists a plain git worktree beside the temp checkout among the calls that stay local.

## Tests

- `TestFarmBar` gains a row for a call in a plain worktree.
  The table gains a `plain` column, so every other row carries `false`.
- `TestGateTest_UnsetDirFollowsTheAnchor` now runs its plain-worktree call with the farm enabled and `--host farm`.
  It checks that the tiers still run in the plain worktree and that the output says tier6 runs on this machine, not the farm.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
