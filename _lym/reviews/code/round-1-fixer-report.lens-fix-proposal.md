```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that were carried out as proposed (F1–F5, F7–F9) and look for concrete cases where a proposal is wrong or breaks something.

**LOW** — `internal/fabriccore/removal.go`, `removalGoesPast` and the `Removal` doc (F3 as proposed). After a transient failure of the records prune, the sibling removal is skipped and the verb reports success with the records branch left behind. The base did not do this.
- **Base:** `removeSibling` at `aabc7b09d` ignored a failed `RecordsRepoRoot` or prune and still called `removeWeftWorktree`, which resolved the root again and could delete the branch.
- **Now:** a failed records `ActionWorktreePrune` breaks the list, so the records `ActionWorktreeRemove` never runs. The rule goes to `removalAfterWorktrees`, and `RemovalFailure` skips the failure.
- **Case:** the pair has no sibling worktree but has a sibling branch, and `storeDir(StoreRecords)` fails once. The `removed_pair` read then resolves the root and sets `SiblingBranchLeft=true` (`remove.go:299-303`). `RemovalResult` omits `sibling_branch`, `DeleteWeftOnOrigin` is false, and no error is returned. The local records branch silently survives.
- **Before the F3 fix:** this case returned an error.
- **Other way:** have the rule list the records removal after the failed prune, as the base attempted it, rather than moving past both.
- **Reach:** narrow, because only an unresolved records root fails the prune. A persistent failure would already fail the earlier records commit or tag. With a persistent one, the new code and the base behave alike.

I found nothing else against F1, F2, F4, F5, F7, F8 or F9:
- **F1:** the base add recorded nothing for the lock restore, and reconcile still records it.
- **F4:** `!action.Local` matches the base's `probesOrigins()`. The only other readers of `action.Local` are the commit and tag runners (`runners.go:419`, `:429`).
- **F5:** `env.sleep = sleep` keeps the old override, nil in the local half.
- **F8:** the moved row keeps the old case's assertion, and its red check failed as expected.

Tool calls:
1. Read the `FieldRemovedPair` read in `remove.go`, `weftBranchExists`, and the uses of `action.Local`. My context did not show these spans or that search.
2. Read the mutation-record lines of `pattern/PATTERN-fabric-core.md`, to check F1's unrecorded effect against them; it raised no finding. My context showed only a one-line grep hit.

I created no throwaway repositories and changed nothing.
