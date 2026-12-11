# lym beam ready, describe and merge-parent act on a beam another machine owns

`beam-ready-skips-owner-check` · Task · bug, landing, cli · starting · Worktree-Create

Depends on: [`dobby-tidy-notice-stalls-tick`](design-dobby-tidy-notice-stalls-tick.md)

Two missing guards in the beam landing verbs of `internal/beamcli`, both reaching `mergeparent.go`.

## lym beam ready, describe and merge-parent act on a beam another machine owns

`internal/beamcli/land.go:185-216` `markReady` checks only `judgeLandEntry`, never `judgeLandOwners`,
which `land` (`land.go:136`) and the pull request verbs (`pr.go:213-232`) call.
`judgeDescribable` (`describe.go:57-69`) and `mergeParent` (`mergeparent.go:34-40`) skip it too.

On a machine that kept its local pair after a hand-over,
`lym beam ready` writes and commits a ready record for a beam the other machine owns, and the flag is final;
`describe` stamps the landing record there, and `merge-parent` files a task into a beam owned elsewhere.

Fix: call `judgeLandOwners` in all three verbs.

## lym beam merge-parent files a task into a beam already flagged ready

`internal/beamcli/mergeparent.go:34-107` checks only `judgeLandEntry`, not `judgeNotReady` or `judgeAwaitingRun`.
The `ready` help (`cli.go:818-819`) says a member filed after the flag never starts.

Run after `lym beam ready`, it files and releases a merge task that never starts,
and the beam's landing is refused while an open entry has the beam as its parent,
so the beam sticks until someone cancels the task.

Fix: refuse when the ready record stands or the run is not at its await row.
