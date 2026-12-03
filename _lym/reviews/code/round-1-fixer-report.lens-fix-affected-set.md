```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check, rerunning each finding's set search over the fix.

Unchecked findings: none. F1, F2, F3, F4 and F5 were each checked.

**no findings**

- **F1:** `_lym/weaver` has a commit path beyond the review's list (`internal/weavercli/wiring.go:115`), and `internal/loomcli/wiring.go:923` is the row's seam. `waitEnd` reads the attempt's start from whichever copy comes next, so an extra commit breaks nothing. The search found no `next commit` wording about this wait in `internal` that the fix should have changed and did not.
- **F2:** the rows that changed phase are Code, Describe, Drift-Verify and Drift-Recheck, plus the narrowed `webster` phase (Weave and the legacy Webster row). The added dobby sentence covers them.
- **F3:** a search of `internal` and `docs` for "tip lacks", "history walk" and "walks nothing" showed no stale statement about wait reading.
- **F4:** `websterStateRel` has no remaining use, and no other production code joins `websterengine.DirRel()` with a state file name. The `filepath.Join(websterDir, stateFileName)` sites inside `websterengine` build on-disk paths in the owning package.
- **F5:** every row mapped to `PhaseReview` in `timingspans.go` is a Code, Drift or Harden row, which the reworded comment names. Outside this change, the `PhaseWrite` comment names only darn, although the hardener's Describe also maps to it.

Tool calls:
1. grep for derivations of Webster's state path: my context showed only `weaverengine/active.go` and `websterengine.StateRel`.
2. grep for phase mappings in `timingspans.go` and its siblings: I had not seen the phase tables.
3. grep for wait-reading and "committed copy" wording in `internal` and `docs`: I had seen only the edited files.
4. grep for commits of the Weaver run directory: my context lacked the full set of commit sites.
5. `git diff 9a14cf816` on `timingspans.go`: I needed the rows that changed phase to check F2's sentence.
