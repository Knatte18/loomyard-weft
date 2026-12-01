# Drop merge-in from beam.pull_request; beam ready waits under review

`beam.pull_request` loses `merge-in` as a settable value.
Under `review`, `lym beam ready` no longer lets a beam's landing squash-merge its pull request before the operator has reviewed it.

## merge-in leaves the settable values

- `beamsetting.PullRequestValues` returns `review`, `off` and `trail`.
  A `merge-in` in any `beam.yaml` layer, or in a `run_settings` beam block, is refused, and the refusal names the three values it takes and the command that sets one.
- The true merge stays internal to the merge run `lym beam merge-parent` files.
  `hubgeom`'s chain builder marks an entry whose slug carries the merge suffix (`darnengine.IsMergeTaskSlug`) as `MergeTask`.
  `dobbyengine.LookupPullRequest` answers `merge-in` when the chain's head is so marked and its project place is a beam's.
  `mergeParent` no longer writes `beam.pull_request` into the filed run's settings, so the beam still keeps the parent's commit as an ancestor.
- A new config reinterpretation, `beam-pull-request-merge-in`, flags each worktree `beam.yaml`, own file or local file, that still sets `merge-in`, naming the values the key takes and the command that sets one.
  It rewrites nothing, since no value stands in for `merge-in`.
  A `merge-in` in the hub's default file is already reported by the reconcile's check of per-task values in that file.
- The legacy carry of beam settings from entries into worktrees no longer writes a `merge-in`.

## lym beam ready under review

- Before it flags the beam, `ready` opens the beam's pull request through the `pr open` sequence when none is recorded.
  When the recorded one's pushed head is not the beam's head, `ready` pushes the beam and resets the pull request's text through the `pr update` sequence.
  A beam with no commit beyond its parent, or whose origin allows no pull request, gets none and lands without one, as any landing under `review` does.
- Under `review`, a recorded pull request that GitHub reports `blocked` passes `ready`, since the approval it owes is what the landing waits for.
- The beam's dobby holds the landing while `reviewWait` finds the recorded pull request neither merged nor approved at the beam's head with no change requested.
  While it holds, it posts one notice to the beam's orch naming the pull request and `lym beam land <slug>`.
  The new `LandState.ReviewWait` marks that notice as posted, so a restart does not post it again.
  Once a reading passes, the landing is asked for as before, and Finalize merges the approved pull request.
- `trail` and `off` keep landing at once.
- The help of `ready` says how the landing follows each mode.
  The help of `land` says it merges the beam into its parent at once and ends a review, so it runs only on the operator's word.
  The orch role's beam and autonomy sections say the same.

## Design decisions

- The issue offered renaming `ready` or adding a verb whose name says it merges.
  `lym beam land` already is that verb.
  It now carries that meaning in its help, and serves as the operator's way to end a beam's review, the way `lym loom pr-continue` serves a run under review.
  `ready` keeps its name, since under `review` it now means ready for review.
- The merge run is recognised by its slug suffix in a beam's project, the rule `openMergeTask` already uses.
  This leaves no settable path to `merge-in` at all.
- The wait sits in the dobby's landing step, not in Finalize.
  Finalize holds the parent lock, and a halt there would read as a fault rather than a wait.
  The step reads GitHub at most once per dobby tick, which backs off to a minute while the beam is idle.

## Tests

- `TestLoadConfig` refuses `merge-in` from the worktree and local layers.
  `TestLookupTaskSettings` refuses a set `merge-in` and answers it for a beam's merge run alone.
  `TestReinterpretPullRequestMergeIn` pins the flag lines.
- `TestMarkReady` covers the open, the update, a pull request blocked for its approval, and an origin that allows no pull request.
  `TestReviewWait` covers each status the wait reads.
  `TestLandBeam` checks that a review wait posts one notice and lands once the reading passes.
- Tests that used `merge-in` as an ordinary value now use `trail`.
  The queued-landing test feeds `merge-in` through the landing's mode seam.

## Merge danger

**Door:** one-way
**Blast radius:** beam
