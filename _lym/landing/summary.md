# Finalize a beam by itself once its pull request is merged

After a beam's pull request was squash-merged on GitHub, `lym beam ready` refused the beam with "the parent branch holds commits the beam lacks".
The only such commit was the beam's own squash commit, so the merge-in it asked for had an empty diff.

What changes:

- `lym beam ready` asks for a merge-in only when merging the parent would change the beam.
  It also passes a parent that has moved on, once the beam's recorded pull request is merged with every beam commit.
- `Finalize` lands a beam whose work the parent's upstream already holds with no merge-in and no gate.
  Under the parent lock it fast-forwards the local parent and records the landing.
  This covers a merged recorded pull request that holds every beam commit,
  and a beam with none recorded whose tree equals the upstream tip's.
- The dobby that lands a beam now reads the recorded pull request.
  Once GitHub merged it with every beam commit and nothing works under the beam, the dobby flags the beam ready and asks for its landing.
  The ordinary landing then removes the pair and marks the project done.

Closes #528

Design decisions:

- The operator's merge on GitHub counts as their word for the whole landing, so no `lym beam ready` is needed after it.
- A pull request merged without some beam commit is never finalized automatically; the beam stays with its orch.
- The dobby runs the same checks as `lym beam ready`, a valid change description among them.
  A refusal is posted once as a landing notice, and the landing is asked for again on later ticks.
- The dobby keeps each reading of an unflagged beam's pull request for a minute, since its loop ticks more often than GitHub should be asked.
- A landing through a beam's recorded pull request now makes one more status call to GitHub, before the parent lock is taken.
- `beamLandReading` moved from `dobbydeps.go` to `dobbybeamland.go`, and the file-length ratchet entry is lowered to match.

Tests: `TestDobbyLandsABeamWhosePullRequestIsMerged` is new and covers the dobby's landing of an unflagged beam, which no test reached.
The other cases are rows and assertions in existing tests.
In `TestFinalize_PullRequest`, the rows that land with no merge assert the parent lock when the parent pair opens,
since such a landing no longer reads the pull-request mode.

To check by hand: squash-merge a real beam's pull request on GitHub and see the dobby land the beam. Only fakes stood in for GitHub here.

## Merge danger

**Door:** two-way
**Blast radius:** beams
