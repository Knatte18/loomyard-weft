```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that were fixed as proposed (F1, F3, F4, F6, F7, F8).

1. **MEDIUM**: `keepTipMovedOff` and the new early `requireTipStands` call (`originreconcilemoves.go`, `destroy.go` `DropLocal`).
   - **Problem:** after F6 and F7, no test fails if either of the two later guards is broken.
   - **Evidence:** the hook in `TestDropLocal_KeepsACommitMadeAfterItTaggedTheTip` commits on its first call, which is now the early check before the removal loop. The test refuses there and never reaches the check before `ResetKeep`.
   - **Tag branch:** `keepTipMovedOff` runs only its `previous == tip` return in any test. Breaking its tag path would move a commit off the branch with no tag, which loses data.
   - **Possible change:** have the existing hook commit on its second call in an added step, which pins the late check. The tag path needs a hook between the read in `requireTipStands` and the reset.

2. **LOW**: `DropLocal`'s `commits_dropped` entry (`destroy.go`, F7's path).
   - **Problem:** when the reset moves a late commit off the branch, the entry lists only `plan.localOnly`, so the record omits that commit.
   - **Evidence:** the entry is appended with `strings.Join(plan.localOnly, " ")` before `keepTipMovedOff` runs, and that function appends only `tag_created`, through `keepArchiveTag`. The doc says `commits_dropped` entries are appended after their effect.

3. **LOW**: the hook docs in `export_test.go` (`SetDropLocalBeforeTipReadHookForTest`) and `originreconcilemoves.go` (`dropLocalBeforeTipReadHook`).
   - **Problem:** both say the hook runs before the tip is read again "to move" the branch. Since F6 it also runs before the read that guards the file removal, so it runs twice per plan.

F1, F3, F4 and F8: no case found against the proposals. Nothing else references F8's old test name.

Tool calls:
- One grep and `sed`: searched for the old test name and read the hook doc in `export_test.go`, neither of which my context showed.

No throwaway repositories created.
