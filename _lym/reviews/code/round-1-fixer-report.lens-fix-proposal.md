```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fixer carried out (F1–F4). I found two LOW cases and nothing BLOCKING or MEDIUM.

1. **LOW**: `internal/weaverengine/strand.go` `classifyAttempt`, the `Need` string (F2's proposal).
   - **Problem:** when the gate's merge succeeds but leaves the tree unchanged, the stop reads "merge the parent branch into the task branch. The gate merged the parent branch's tip X, which left the tree as it was, so the findings stand."
   - **Why it matters:** the parent is told to do what was apparently just done. It also gets none of the budget findings or their way forward, since only the merge note is quoted.
   - **Evidence:** `MergeForBaselines` (`internal/verifytree/parentmerge.go`) returns `moved=false` with that note. Its docstring says the upstream tip "can lack a landing the local parent branch holds". The step can still be done by merging the local branch, which the text does not say.

2. **LOW**: `internal/weaverengine/strand.go` `batchGateClosure`, `unmerged.note` set only when `!moved` (F2's proposal).
   - **Case:** the upstream parent tip holds unrelated commits, while the baseline-lowering landing is only on the local parent branch.
   - **Result:** the merge moves the tree, the second verify still fails budget-only and terminally, and the note stays empty. An `OK` report then gives `verdictFailed` and climbs a rung with nothing to build, which is the behaviour F2 objected to.
   - **Limit:** the next attempt's merge leaves the tree unchanged and then stops for the parent, so one attempt is wasted. F2's stated premise (conflict or refusal) is covered.

I found no concrete breakage in F1, F3 or F4 as proposed. For F4, `ParseVerifyRun` reads test identities from the gate's failure report first, so the check also sees failures when the log is a gate report.

Tool calls:
- One Bash call reading `internal/runplan/verifyparse.go`, `faultedOnFarm` and `failedOnShortage`: my context had only their names and the review's description of them.

I created no throwaway repositories.
