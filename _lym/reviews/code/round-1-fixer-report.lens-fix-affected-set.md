```yaml
lens: fix-affected-set
outcome: reported
```

Task: affected-set check of the fix, rerunning the searches behind findings whose premise is a set of callers, consumers or sites.

**Findings left unchecked (no set premise, search not rerun):** F3, F4, F5, F7, F9, F10. F1, F2, F6, F12 and F13 were checked. F8 and F11 are `decision` class and were not fixed.

**Fork findings**

1. **LOW. New field `RemoveResult.OwnSiblingBranchKeptReason`, and the F1/F2 set of result consumers.** `internal/pairteardown/originseams.go:192` appends only `result.Removal.CodeBranchKeptReason` to `TeardownReport.Kept`, so a kept own branch goes unreported there.
   - That path runs a local teardown (`Request{Local: true, ...}`), and a local removal also deletes the slug's own branches.
   - An own code branch kept by the gate, or an own records branch whose delete fails, therefore leaves no reason in the report. This is the symptom F1 and F2 describe, at another consumer.
   - The change would be to append `OwnBranchKeptReason` and `OwnSiblingBranchKeptReason` there when non-empty.

2. **LOW. The F13 set of `remove` documentation.** The fix updated `internal/fabriccli/doc.go` and the help text, but not the `remove` description in `docs/overview.md:619-624`.
   - That text says `remove` deletes "the pair's local task branch" and that "the envelope reports the outcome as `code_branch_deleted` and `code_branch_kept_reason`".
   - It says nothing about the slug's own branches after a checkout, or the `own_branch*` keys.

**The other checked sets are covered**
- **F6:** every caller of `ResetParentToOrigin`, `ResetToOrigin` and the pusher's `AheadByOnly` seam has the new signature. `loomcli/landingdeps.go:1245` only reads through `fabricengine.AheadByOnly`, whose signature is unchanged. `runpusher/doc.go:48` still holds.
- **F12:** the construction and read sites of `PendingTeardown` tips are covered. The follow-up job's own failure path (`remoteteardown.go:388`) already builds its push from `job.Then.WeftTip`. A main-job failure records a way forward that names only the main tip, which is outside F12's "no way forward recorded" fix.
- **F2:** `prcli/cli.go:169` prints no branch fields at all, so it has no matching gap.

**Tool calls**
1. Grep for readers of the remove result's branch fields: my context lacked consumers outside the files read.
2. Grep for readers of the pending-teardown tips and `Then`: my context lacked the sites in `remoteteardown.go` and `teardownchild.go`.
3. Grep for docs naming the remove envelope keys: no non-Go docs had been searched for them.
4. Grep for callers and mentions of the parent reset: needed to confirm every caller after the signature change.
5. Read of `docs/overview.md`, `originseams.go` and `landingdeps.go` spans: none of them was in context.
6. Grep for uses of `ParentAheadByOwed` and `.Removal.`: needed to find other result consumers and any other reset path.

I created no throwaway repositories.
