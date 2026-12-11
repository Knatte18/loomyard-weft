---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: handler
    location: docs/research/bug-hunt-sessions.md:7
    summary: The diff fixes two faults filed by the bug-hunt-sessions study but leaves the study's preamble outcome and its index entry calling them open, against PATTERN-research-preamble.
    fix: "In docs/research/bug-hunt-sessions.md, rewrite the preamble's `outcome` (lines 7-9) so it names five of the twelve filed faults as fixed: dobby-tidy-notice-stalls-tick, dobby-land-notice-ends-episode, dobby-watch-drop-hides-stop, beam-ready-skips-owner-check and beam-merge-parent-after-ready, and says the other seven stay open. Keep `status: open` and keep the outcome opening with `open;`. In docs/research/README.md, change the bug-hunt-sessions entry's `Outcome:` line (line 65) to the same text. Leave the rest of the report as it is. cmd/lym/researchpreamble_test.go checks that the two outcomes agree with the report's status."
---

### [BLOCKING] The study whose two faults the diff fixes still lists them as open

**Location:** docs/research/bug-hunt-sessions.md:7

**Issue:** `PATTERN-research-preamble` says: "A change that acts on a study, declines it or replaces it updates the report's preamble and its index entry in the same change".
The bug-hunt-sessions study files `beam-ready-skips-owner-check` and `beam-merge-parent-after-ready` (docs/research/bug-hunt-sessions.md:50 and :55).
This diff fixes both, and this task's slug is the first of them.
The preamble's `outcome` and the index entry at docs/research/README.md:65 still name only three fixed faults and nine open.
The merge base commit 426182d72 fixed three other faults from the same study and updated both texts in that commit, so the repository already follows this practice for this study.
Because the constraint is listed, missing it is BLOCKING.

## Rejected

- The ready, describe and merge-parent tests have no row for a parent owned by another machine (focus 4). All three verbs reach that refusal through the same `judgeLandOwners` call that the new owner rows exercise, and TestLand's `ParentOwnedElsewhereRefusedNamingRootAdopt` and `NestedBeamsParentOwnedElsewhereRefusedNamingItsBeam` rows cover the parent branch. Under the rubric, a missing test for a single case is not a finding.
- TestMarkReady has no row for a flagged beam owned elsewhere (focus 4). The owner check runs before the `Ready` read whatever the flag says (land.go:187), so the unflagged owner row already pins it. A missing single case is not a finding.
- `judgeBeamHere` runs before the `Ready` read in `markReady` (focus 1). The board entry says the flag is final and asks for the owner check in `ready`. Refusing a flagged beam owned elsewhere keeps a non-owner machine from committing a leftover record, which PATTERN-owner-machine requires. The doc comment (land.go:184), the help (cli.go:842-843) and doc.go:75 all describe that order correctly.
- Order and wording of the refusals after the helpers were replaced (focus 2). `judgeAwaitingBeam` makes the same calls in the same order as the removed `judgePullRequestVerb`. `describe` keeps its old order and gains only the owner check after the entry check. No call site of either removed helper remains.
- Way forwards that name `lym beam merge-parent` in a state where it now refuses (focus 3). `judgeParentMerged` and `judgeRecordedPullRequest` run only from `judgeReadyLanding`, which runs on an unflagged beam after `judgeAwaitingRun`. `judgeOpenable` runs after `judgeAwaitingBeam`. The help at cli.go:94 and :846 describes those same paths.
- mergeparent_test fixtures (focus 5). `w.ready["b"] = false` overrides the flagged default from `newLandWorld`. The `longBeam` row reads false from a missing map key, which is Go's guaranteed zero value, and it adds the Beam-Await run that it now needs. Each row still tests what its name says.
- The describe doc comment's claim about "on another machine" (focus 6). The owner refusal keeps a non-owner machine from recording the description, and that includes the dobby's rewrite through `rewriteDescription`. The new comments follow the package's conventions.
