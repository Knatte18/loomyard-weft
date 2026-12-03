# A plain worktree tier run can be placed on the farm

`farmbar-plain-worktree` · Task · bug, gate, farm · running · Code-Burler-Review

## Seen (2026-12-03, stays-local-claim-and-test)

`internal/gatecli/run.go` resolves `placeOn` and starts the farm listener only in the hub own worktree, with the comment that a farm run ships the tree of the hub worktree, so a plain worktree tiers run on this machine.
`farmBar` in `internal/gatecli/farmroute.go` has no case for a plain worktree, though: a call there in a hub with the farm on reaches `placeTier`, and with a listener another call started it can lease the farm and ship the plain worktree tree.
Unverified by a run.

## Idea

Give `farmBar` a reason for a plain worktree, so its tier runs stay local, and a `TestFarmBar` row for it.