---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
---

## Changes

Commits: `bfc8c5403` (F1, F2, F3, F6, F7, F8, F9, F11), `661a27ed7` (F5), `b2432f693` (the self-check) and `035562087` (the verify repair).

- F1: all four edits as proposed, with the two new rows in `TestFinalize_PullRequest` (the parent lacks the merge; merged into another branch) and the row "merged into another branch" in `TestDobbyLandsABeamWhosePullRequestIsMerged`.
  Sibling texts that state the merged-beam condition now name the parent branch.
- F2: a landing of a recorded merged pull request passes a stop whose only cause is the run's code branch gone from origin, in both owner checks.
  A later push of the beam's pair still targets the deleted branch; the change description states that limit, read from the code and not run.
- F3: the sentence is added under `## Pull request mode`.
- F5: `reviewWait` runs only for a flagged beam, and a refused landing request is repeated from memory for `mergeWatchInterval`,
  unless the beam's ready flag changed since, or the beam stopped passing.
  The verify command failed on the first form of this change:
  `TestHubLandDeps_Flow/DobbyLandsOnlyAFlaggedBeam` got the refusal of the unflagged beam after the beam was flagged.
  The remembered refusal now holds the flag it was made under.
  That test covers the ask anew after a flag change; no test covers the one-minute bound or the drop of a refusal.
- F6, F7, F8, F9, F11: the texts as proposed, F6 later narrowed by the self-check.
- F10: the description names the test as not run by the verify call.
  A later `lym gate test --guards` call ran it and it passed, so the sentence says that in place of the command to run.

Outside the findings: the guard run failed on two things the fixes caused.
`internal/landingshed/finalize.go` passed its line ratchet, so comment lines there were cut.
The `pull-request-edit` replay read the two new `Status` fields, which its recording lacks and which no hand may add,
so `internal/testkit/ghrec/scenarios_test.go` now reads the fields the recording holds; it compares the same values as before.

Red checks, each with the covered code broken, run at tier 0 and seen to fail, then restored:

- `TestFinalize_PullRequest/AMergedPullRequestWhoseMergeTheParentLacksLandsThroughTheOrdinaryMerge`: parent check disabled; 0 parent-side merges, want 1.
- `TestFinalize_PullRequest/APullRequestMergedIntoAnotherBranchLandsThroughTheOrdinaryMerge`: base check removed; 0 parent-side merges, want 1.
- `TestFinalize_PullRequest/AMergedPullRequestWhoseCodeBranchOriginDeletedStillLands`: exception disabled; `stuck`, want `done`.
- `TestFinalize_PullRequest/AnotherStopBesideTheDeletedCodeBranchStillStopsTheLanding`: other stops let through; `done`, want `stuck`.
- `TestDobbyLandsABeamWhosePullRequestIsMerged`, "merged into another branch": base check removed; the beam was flagged.
- `TestClient_Calls/Status`: the two fields left unfilled; `Base` and `MergeCommit` empty.

## Self-check

- fix-code-correctness, LOW, a remembered refusal outlives its landing episode: fixed; the refusal is dropped when the beam stops passing.
- fix-proposal, MEDIUM, F6's texts promise a dobby landing for a pull request merged into another branch or without a beam commit: fixed in `pr.go`, `cli.go` and `beamcli/doc.go`.
- fix-proposal, LOW, F10's sentence asks to run a test that has since passed: fixed.
- fix-code-consistency, LOW, sibling comments lack the parent-branch condition: fixed.
- fix-code-consistency, LOW, the `prOpen` comment names Finalize for a merged pull request: fixed.
- fix-code-consistency, LOW, the `API.Status` comment lacks the new fields: fixed.
- fix-code-consistency, LOW, `landingshed/doc.go`'s "So does a beam with none recorded" follows the wrong sentence: fixed.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
