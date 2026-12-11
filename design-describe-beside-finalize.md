# Write the change description while Finalize merges and gates

`describe-beside-finalize` · Task · enhancement, landing, loom, shed

Depends on: [`finalize-narrow-tiers`](design-finalize-narrow-tiers.md), [`drop-friction-reflect-row`](design-drop-friction-reflect-row.md)

## Seen

The run-time savings study (`docs/research/run-time-savings-study.md`, rank 4) found Describe running alone before Finalize, a median of 69 s a run,
while Finalize's merge-in, queue entry and pre-verify gate run unlocked for minutes. Overlapping them saves about 1 minute a run.

The finalize-narrow-tiers run found three obstacles:

- PR-Review sits between Describe and Finalize and builds the pull request's title and body from the change description (`internal/landingshed/prreview.go` `pullRequestText`), so Describe must finish before a PR landing's review.
- Shed runs one row at a time; a Describe session beside Finalize would share the task worktree with Finalize's merge-in, merge fixer and conflict session, and Describe's clean gate and merge-base diff race those merges.
- Finalize's producer is already over the file-length cap.

## Idea

Design the overlap so it settles the PR-Review order (for example, overlap only on direct landings, or run Describe beside the pre-verify gate on a frozen tree) and the shared worktree, then build it.