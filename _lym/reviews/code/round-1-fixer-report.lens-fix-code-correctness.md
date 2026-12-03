```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code the fixer changed.

I traced `runKeyLints` and `commentLintBase` through these inputs: outside a hub, no merge record, an unreadable record, a record with a `MergedTip`, a failing `fabric.Open` or `MergeBase`, and a key with and without `comments`, on both `run.go` call sites. I found no wrong result and no broken caller. `adoptcli`'s `RunGate` caller only gets one extra line in its check log. The new test row and the narrowed `TestRenderPrompt` string were both shown red with their code broken.

Findings:

1. **MEDIUM**, `internal/gateslot/template.yaml`, new sentence "Inside a hub comments lints from the merge base with the pair's parent branch".
   - The F2 change in the same round makes this wrong whenever the run has a merge record with a `MergedTip`.
   - `commentLintBase` then returns `fabric.MergeBase(record.MergedTip)`, and its own doc comment says the local parent branch can lag that tip.
   - `internal/gatecli/doc.go` states both cases; the template states only the fallback.

2. **LOW**, `contracts/stencils/gatefix/gatefix-body-darn.md` and `contracts/stencils/webster/webster-body-verify-fix.md`, new text "do not chase it: fix only the listed failures, then write your reply".
   - The bullet covers a failure that is both unlisted and not caused by the fixer's edits.
   - "fix only the listed failures" also reads as forbidding a fix for an unlisted failure that the fixer's own edits did cause, which the bullet's condition leaves as the fixer's to fix.
   - Wording such as "do not chase it, and finish the rest of your work" avoids this.

3. **LOW**, `internal/gatecli/failurereport.go#commentLintBase`, the new merge-record branch.
   - No test drives a record with a `MergedTip` that differs from the local parent branch's merge base. The new row in `TestGateTest_DiffBaseDerivation` runs only the fallback.
   - Deleting the whole record read would restore the F2 defect (the parent's own comment lines reported, and a `--base` unlike the darn gate's) with every test still passing.

Tool calls: one, a combined grep. It read `internal/adoptcli/check.go` for its `RunGate` output handling, searched for import-enforcement tests that mention `loomengine` or `landingshed` (my context had no view of either; the hits are other packages' seam tests, which I did not open), and read the `lint-comments` registration in `internal/loomcli/cli.go`. I created no throwaway repositories.
