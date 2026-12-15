```yaml
lens: code-correctness
outcome: reported
```

Task: run each function, branch and error path the diff changes with concrete inputs, under the code-correctness lens.

**List: function or branch, case run, result**

H is `HeadroomBytes` and Max is `MaxOverviewBytes`.

1. `pattern.HeadroomLimit`
   - nil base, merged 0: returns H. Correct.
   - merged negative (overview absent after the merge, excess above 0): `max` drops it. Correct.
   - merged Max+30: clamped to Max. Correct.
2. `pattern.Headroom`
   - head equal to the limit passes, head nil passes, and base over the line with head at or below base passes. All correct, and identical to the old rule when merged is 0.
3. `patternlint.Lint`
   - Empty base reads HEAD, `HEAD..HEAD` lists no merge, so merged is 0. Correct.
   - Unreadable base: `ls-tree` fails and the error is returned, never a finding. Correct.
   - Verify gate caller: it refuses a dirty tree first, so reading the working tree equals reading HEAD. Correct.
4. `patternlint.BaseAt`
   - Empty revision is refused, an absent overview gives nil bytes, and a failure of either read is wrapped and returned. Correct.
5. `mergedBytes`
   - No merge: 0. Correct.
   - One merge, the issue's shape (+150 and +150 from H-200): before is H-50, excess 0, limit H+100, passes. Correct.
   - Second merge: the recursion runs over `fork..branchTip` with the earlier parent tip as fork, gives H+100, excess 0. Correct. It terminates, since each range is shorter.
   - Branch 50 over before the merge: excess 50, "cut 50". Correct.
   - Branch over before the merge, with the excess already gone in the merge commit: **wrong**, finding 2.
   - `MergeBase`, `readOverview` or recursion failure: returned. Correct.
6. `latestParentMerge`
   - Empty listing: not found. Correct.
   - Merge of a sibling branch the base lacks: skipped. Correct as documented.
   - Task under a beam that merges the beam's own parent: skipped, **wrong** for the goal, finding 1.
   - `rev-list` or `IsAncestor` failure: returned. Correct.
7. `runLints`
   - comments and pattern with a base: `recheck` and the way forward name the base. Correct.
   - Lint error with a base: `recheck` set, way forward stays "re-run the same command". Correct.
   - tiers, or an empty base: no `recheck`. Correct.
8. `runKeyLints` and `branchLintBase`
   - Merge base error: one stderr line per branch-base lint, then HEAD is used. Correct.
   - Outside a hub, no parent, unreadable record: falls back as documented. Correct.
   - Same order of sources as the verify gate's `taskMergeBase`. Correct.
9. `patternPlanFindings`
   - Merged size equal to the overview with a same-size line passes; a longer line is flagged. Correct.
10. `cardHeadroomFindings`
    - Card 1 grows past the limit and card 2 is neutral: only card 1 is flagged. Correct.
    - Base over the line, card 1 shrinks, card 2 regrows up to the base size: passes, as the card gate now does. Correct.
11. `PatternBaseReader`
    - nil reader, reader error, empty answer. Correct.
12. `lintPatternCmd`
    - With and without `--base`, finding and error envelopes. Correct.
13. `lintStepParentMerge`
    - I recomputed all five rows by hand (pass, pass, cut 20, cut 50, cut 30). Correct.

**Findings**

1. **MEDIUM, design**, `internal/patternlint/lint.go:126`
   - **Summary:** A task filed by `lym beam merge-parent` is still charged the combined growth of the merge it exists to make.
   - **Case:** The beam and its parent each grow the overview by 150 bytes from H-200. The task branches from the beam and merges the beam's parent.
   - **Trace:** The task's merge base is the beam tip, since the beam is the task's parent branch. The merged commit is not an ancestor of that base, so `IsAncestor` answers false and `MergedBytes` is 0. The limit is H, the overview is H+100, and both the verify gate and the gate's `pattern` step say "cut 100 bytes".
   - **Why it matters:** This is the issue's failure, where neither side breaches the line and the merge is refused, on the one task kind whose whole change is a parent merge.
   - **Evidence:** `internal/patternlint/lint.go:111-135`; `internal/loomcli/subjects.go` `taskMergeBase`; `internal/beamcli/doc.go:201-203` (the verb files a darn task in the beam's project). A throwaway repository of this shape listed the merge in `beam..HEAD`, and `merge-base --is-ancestor main beam` exited 1. I did not run the lint itself on it.
   - **Fix direction:** Also recognise a merge of the beam's own parent branch, or tell the lint which merged tips count as a parent's.

2. **LOW, design**, `internal/patternlint/lint.go:107-108`
   - **Summary:** The excess is subtracted from the merged size even when the merge commit no longer holds it, so the branch is charged twice.
   - **Case 1, resolution cuts the excess:** From H-200 the branch adds 250 (before is H+50, excess 50) and the parent adds 150. The conflict resolution cuts the 50 excess bytes, leaving H+150. The limit becomes H+100, so the lint says "cut 50 bytes" although they are already cut.
   - **Case 2, shared text:** The branch's 250 bytes include the parent's 150, for example by cherry-pick. The merge leaves H+50, the limit falls to H, and the lint says "cut 50 bytes", though the branch's own 100 bytes never passed the line alone.
   - **Evidence:** `internal/patternlint/lint.go:99-108`. Both cases are worked by arithmetic, not run.

**Tool calls**

1. Grep for fast-forward and merge forms, plus `pattern/PATTERN-landing.md`: whether a landing can take a parent merge off the first-parent line. My context lacked how landings build history. It names no such case: a non-squash landing never fast-forwards, and the parent's own move runs over landing commits.
2. Grep for `merge-parent`: how a beam takes in its parent, which the manifest did not cover.
3. Throwaway repository `.scratch/gitcheck-code-correctness`: checked the merge listing and ancestry for finding 1. I removed it in the same command.
