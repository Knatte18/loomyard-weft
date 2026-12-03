# Keep a plain worktree's tier runs off the farm

A `gate test` call in a plain git worktree of a hub's repository is meant to run its tiers on this machine:
`run.go` skips starting the farm listener there, because a farm run ships the tree of a worktree of the hub.
`farmBar` had no case for such a call, though.
With a listener another call had started and the farm on, a tier run in a plain worktree passed every bar and could lease the farm.

`execution` now carries `plain`, set when the call runs in a plain worktree,
and `farmBar` returns a reason for it, so placement keeps the tier run on local slots.
`TestFarmBar` gains a row for the plain-worktree call, and its other rows run with `plain` false.
The package doc's farm section names the plain worktree beside the temp checkout as a call that stays local.

## Design decisions

- The bar sits beside the temp-checkout bar, ahead of the hub and slot checks,
  since a plain worktree is inside a hub and holds slots of its own, so those later cases never catch it.
- The flag lives on `execution` rather than `testRequest`: the plain root is resolved when the gate loads,
  and `execution` already carries the other call-wide facts placement reads, such as `inHub` and `placeOn`.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
