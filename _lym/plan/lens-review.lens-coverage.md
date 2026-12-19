```yaml
lens: coverage
outcome: reported
```

Coverage lens on the plan: every decision and acceptance criterion traced to a card and the test that reaches it.

**BLOCKING — D8 baseline raises (cards 8, 10, 12, 13, 14, 15, 16, 17, 18): the raises name the package by directory, so the verb gets the wrong argument.**
- These cards run `lym gate baseline raise internal/<package> --reason …`.
- D8 says the package is named "by its import path, since the verb refuses a directory path".
- `lym gate baseline raise --help` says a package is "named as go test -json names it", which is the import path (`github.com/Knatte18/loomyard/internal/<package>`).
- Only card 2 spells it that way.
- The other raises do not hold, so the test-count finding fails those cards' gates.
- The overview's "Decision: baselines and test counts" repeats the short form.

**MEDIUM — D8 and D9 figures, and the criteria "Review: the change description states…" and "quotes each package's `redundancy:` line": no card gets the figures into the change description.**
- Cards 1, 19 and 24 write the figures to `_lym/landing/test-cut-figures.md`, and the overview says "the `Describe` writer copies" them.
- `_bolt/_lym/stencils/landing/landing-template-describe.md:21-31` lists the only sources the writer reads: the decision record, the board entry, `git diff` of the code task branch, and the run records.
- That file is not among them, and `_lym/` is the records side, not the code diff (the directory does not exist yet).
- So the figures and the redundancy lines reach the description by no named route, and the two Review criteria are not carried.

**MEDIUM — D3 (remove's choices): card 13 moves only part of remove's rule set.**
- Card 13 lists `removeVerdict`, `stoppedRemoveRefusal`, `stopsRemoval` and `reconcileForRemove`.
- It does not move these choices of `internal/fabriccli#remover.run` (remove.go:63-121):
  - the local-removal request when the verdict is ended or owned elsewhere;
  - `--remote` being dropped;
  - the `QuietWait`, `RefuseWhenBusy` and `QuietAtQuestion` request;
  - `ErrPairNotFound` with `--remote` going to `settleGonePair`.
- It also does not move `internal/fabriccli#remover.settleGonePair`.
- D3 says remove's choices move into `fabriccore` with a row. These stay in the CLI, proven only by `TestRemover` (remove_test.go:151), and no card names that test's fate.

**MEDIUM — D7 "no rule is left untested" (card 22): the refusal `TestReconcileForRemove_FailsWhenTheRecordsRepositoryIsMissing` pins loses its test.**
- Card 22 deletes it "where card 13's rows and the pair-life flow hold them".
- That test pins the refusal of any error other than "remote not configured" (remove.go:257) when the records repository is missing.
- Card 13's `RemoveOriginUnreachable` holds only the not-configured-means-unreachable rule and says "any other error is still refused by the CLI", with no row.
- Card 14's flow reaches only the unreachable case.
- This refusal guards a destructive verb against acting on a broken records side. It is critical under the test-economy rule, yet after the cut no test reaches it.

**LOW — D6 pairteardown flow vs card 21: the flow has no review-pair step, so the test sent to it has nowhere to go.**
- Card 21 step 1 sends `TestRemovalsOfAReviewPair` to `TestTeardown_EndedPairFlow`.
- Card 16's flow lists orphan, bench, hand-over and run-read steps, but no review pair.
- Card 15 gives only `removalOf`'s request a row. `IsReview`'s three ordered reads (removal.go:37-56) are held by neither a row nor the flow.
- Either the test must stay or the flow needs the step; neither card says which.

**LOW — D6 landingshed flow (card 8): nothing asserts the records hand-off.**
- The flow asserts `Done`, the parent's tip and the file it holds.
- No assertion reads what the records hand-off (`pushParent`'s records branch) leaves, such as the records pushed to origin. The step is covered only because a failure would stop the outcome being `Done`.

Tool calls made:
- `lym gate baseline raise --help`: to check which package spelling the verb accepts; my context had only D8's statement.
- A grep for `tiergate.Require(t, 2)` across the six packages, plus a grep of the describe stencil: to confirm card 19's tier2 claim and find the describe stencil's sources (confirmed: only `pairteardown` holds tier2).
- `sed -n 17,60p` of `landing-template-describe.md` and `ls _lym/landing`: to read what the Describe writer reads; my context lacked that stencil.
