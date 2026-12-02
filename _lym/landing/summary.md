# Drop merge-in from beam.pull_request; beam ready waits under review

`lym beam ready` used to land a beam at once, whatever the parent's `beam.pull_request` said.
`landingshed.ResolvePullRequest` marked every beam's pull request `MergeAtOnce`,
so a beam under `review` was squash-merged on GitHub with no review gate.
It is the parent's most consequential merge, and it skipped the review that every task landing under `review` gets.
This change makes the beam wait, and it removes `merge-in` from the values a user can set.

Closes #361

## What changes

### `lym beam ready` under `review`

- Under `beam.pull_request: review`, `lym beam ready <slug>` opens the beam's pull request, or brings the recorded one to the beam's head.
  It then flags the beam ready.
  The beam's dobby holds the landing until GitHub reports the pull request merged,
  or open and approved at the beam's head with no change requested.
  It posts one notice naming the pull request to the agent session that supervises the beam (the `agentname.RoleOrch` session),
  and it asks for the landing once the review is over.
- `trail` and `off` keep today's behaviour: the dobby asks for the landing at once.
- A beam with no commit beyond its parent, or an origin that lacks a fact a pull request needs, lands with no pull request, as a task under `review` does.
- Under `review`, a recorded pull request that GitHub reports blocked and not draft passes the refusals of `lym beam ready`.
  The approval GitHub still owes is what the landing waits for.
  A closed pull request still refuses, and it keeps a flagged beam waiting.
- `lym beam land <slug>` ends the wait and merges at once.
  Its help and `lym beam ready`'s help now say so, and so does `lym beam ready`'s way-forward line.
  `lym beam land` refuses a call from any agent session whose role is not `agentname.RoleOrch`; a shell with no agent name passes.
  That check is a guardrail against a mistaken call, not a barrier.
  The dobby's own request for the landing, made once the review is over, is exempt.
- `contracts/orchrole/role-beams.md` and `contracts/orchrole/role-autonomy.md` describe the new flow.

I did not rename `lym beam ready`.
Its help says it merges once the review is over, and `lym beam land` already is the verb whose name says it merges.

### `merge-in` is no longer settable

- `beamsetting.PullRequestValues()` is now `review`, `off`, `trail`.
  Every config layer and every `run_settings` refuses `merge-in`, naming the kept values.
- The true merge stays internal.
  `dobbyengine.LookupPullRequest` answers `merge-in` for a beam's merge task alone,
  recognised by `darnengine.IsMergeTaskSlug` and carried in the new `TaskSettingPlace.MergeTask`.
  `lym beam merge-parent` therefore no longer writes `beam.pull_request` into the task's `run_settings`.
- A new reinterpretation, `beam-pull-request-merge-in`, reports through `lym config reconcile`
  each worktree `beam.yaml` that still sets `merge-in`, with the command that sets a kept value.
  It rewrites nothing, since no value stands in for `merge-in`.
  A `merge-in` in the hub's `beam.yaml` is expected to fail the `CheckLocalValues` value check that file already gets,
  now that `PullRequestValues()` omits it; no test in this change shows that.
- The same reinterpretation deletes a `merge-in` from a task's stored `run_settings` (`RenameRunSettingsValues`),
  and `CarryBeamTaskSettings` no longer carries one into a worktree.

## Design decisions

- The review wait lives in the dobby's landing step (`dobbyengine.landBeam`) rather than in `lym beam land`.
  A new `LandReading.AwaitsReview` field and a `review_wait` flag in the dobby's `LandState` keep the wait notice to one per episode.
  The landing is asked once a later reading passes.
- The wait's end is read from GitHub (`reviewWait` in `internal/beamcli/land.go`) at the beam's head,
  so an approval of an older head does not release the landing.
- An open pull request whose pushed head differs from the beam's head is brought current by `lym beam ready` through the `pr update` sequence, not left stale.

## To check by hand

- Run `lym beam ready` on a beam under `review` against a real GitHub origin.
  I did not run that.
  Check that the pull request opens, the dobby posts the wait notice and holds,
  and the landing starts after an approval or a merge on GitHub.
- Run `lym config reconcile` on a hub whose worktree `beam.yaml` or a board entry's `run_settings` still sets `merge-in`.
  I did not run that either.

## Merge danger

**Door:** one-way
**Blast radius:** config
