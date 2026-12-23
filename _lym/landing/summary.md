# Land a beam on its own once its pull request is merged on GitHub

Squash-merging a beam's pull request puts a commit on the parent branch that the beam does not have, although the trees can be equal.
`lym beam ready` then refused and asked for a `lym beam merge-parent` with an empty diff.
A beam merged on GitHub also waited for `lym beam ready`, and was merged with its parent and verified again before the landing was recorded.

What changes:

- `lym beam ready` refuses a parent only when merging it would change the beam.
  It also passes any parent once the recorded pull request is merged into the parent branch with every beam commit.
- The beam's dobby reads the recorded pull request about once a minute.
  Once it is merged that way and nothing works under the beam, the dobby flags the beam ready and asks for its landing.
  A refusal is posted as a landing notice.
  A repeated landing request within a minute gets the same refusal from memory,
  unless the ready flag changed or the beam stopped passing in between.
- Finalize lands such a beam with no merge-in and no gate:
  under the parent lock it fast-forwards the local parent to its upstream and records the landing.
  A beam with no pull request recorded, whose tree equals the upstream tip's, lands the same way, also under `trail`.
- A code branch that GitHub deleted after the merge does not stop that landing.
- `pullrequest.Status` now carries the pull request's base branch and merge commit.

Closes #528

Design decisions:

- A pull request merged into another branch, or without every beam commit, does not land the beam this way.
- A merged pull request counts as landed only when the local parent, brought level with its upstream, holds the work.
  It holds it by content or by having the merge commit as an ancestor.
  Otherwise the ordinary landing merges it.
- While the recorded pull request is still open, GitHub's state alone decides.
  A parent whose tree already equals the beam's does not let the landing skip the merge then:
  the beam lands by the merge of that pull request, after the usual merge-in and gate.

To check by hand:

- `landMergedBeam` in `internal/landingshed/finalize_mergedbeam.go`:
  a merged recorded pull request must not be recorded as landed while the local parent lacks its work.
  No test of its own covers a hub with pushes skipped, a parent with no upstream,
  or a fetch that does not show the merge yet.
- `syncForMergedBeam` in the same file and `originReconcile` in `internal/landingshed/finalize_owner.go`:
  a head branch deleted by GitHub must not stop the automatic landing.
  A later push of the beam's pair still targets the deleted branch; this is read from the code and has not been run.
- No test covers the one-minute bound on repeated landing requests, or the dropping of a remembered refusal.
- The doc comment of `judgeParentMerged` in `internal/beamcli/land.go` says a merged pull request passes
  whichever branch took the merge.
  That is wrong: `mergedWithEveryCommit` requires the beam's parent branch.

## Merge danger

**Door:** two-way
**Blast radius:** landing
