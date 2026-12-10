```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. For each function and branch the diff adds or changes, I ran one concrete input through the code by hand.

**Functions and branches, the case run, and the verdict**
- `runpusher.DecideParentPushRead`: I ran nil tips on a prime target, which gives `{Owed:false, AnyRefusal:false}`, and two tips on a beam pair, which gives `{true, true}`. This matches the old `len(tips) &gt; 0` and `parent.Pair` inline code. Correct.
- `parentPushState` (landingparentpush.go:36-57): the `OwedTips` error is returned as before. When `AnyRefusal` is set, `RefusedPushStands` answers, and otherwise `TargetRefused` does. A false result returns before the way-forward read. This is unchanged. Correct.
- `runpusher.StandingFailedPush`: I ran nil records, which gives no record and false. I also ran a prime caller with an empty `recordsBranch` against a records record whose Branch is `""`. That still matches, which is the same as the old loop. Correct, and behaviour is unchanged.
- `parentFailedPushWayForward`: the not-found case returns `""` with nil error, and a found record returns `FailedPushWayForward(record)`. Both match the old loop exactly, and the branch-read errors are untouched. Correct.
- `loomcore.UnknownRiskProfile`: a known name gives nil. An unknown name gives the same message, because `known` is `profiles.Names()`, the sorted keys of `ByName`. That makes `slices.Contains(known, name)` the same as the old map lookup (runprofile.go:118-119). An empty `known` list gives "known: " as before. Correct.
- `loomcore.RiskCapsRefusal`: soft 5, hard 3 gives the old message with the hard cap first and the budget second. Equal caps (2, 2) give nil, matching the old `hard &lt; soft` test. Correct.
- `loomcore.RiskHardCapRaise`: own 0 gives `""`. A negative `own` also gives `""`, which matches the old `&gt; 0` test. `hardKey` is now computed even when the result is unused, which is pure and harmless. Correct.
- `RedFirstLiftPassesClosedScope` (decision.go:1094): nil labels give false, and `["enhancement","bug"]` gives true. This is the same as `slices.Contains`. Correct.
- `ClassifyTreeScope` and `darnTreeScope`: an unscoped diff gives `TreeScopeOff` and returns `("", false, nil)`, matching the old `"", scoped` with scoped false. A scoped diff with no targets, including the empty diff (darnengine/config.go:258-260 returns nil, true), gives `TreeScopeNothing` and returns `("", true, nil)`. Targets give `keyCall + " " + join`. The `call` error path is unchanged. Correct.
- `ClassifySubjectPath` and `documentSubject`:
  - Absent path: the stat error is `ErrNotExist`, so `exists` is false. `info` is nil, but `exists &amp;&amp; info.IsDir()` short-circuits, so there is no nil dereference. The path hashes as absent, and the `continue` is kept.
  - Other stat error: `exists` is true and `err` is non-nil, so the "read review artifact" error is returned as before.
  - Directory: it hashes as a plan, and the `continue` is kept (subjects.go:61-65).
  - Decision record: the path is compared after `filepath.Clean` on both sides, where the old code cleaned the record path once at the top. The result is the same.
  
  Correct.
- `hashPlanDirectory` and `PlanSubjectFiles`: subdirectories are dropped before the filter, so a directory named `01-x.md` is still excluded. The filter is the same, and `slices.Sort` orders the same as `sort.Strings`. An empty directory gives nil names and hashes nothing, as before. Correct.
- The split parent push flows:
  - Each flow copies the runs template through `newRegisteredRunsFixture` (runshub_helper_test.go:78-93), the same setup the old single flow used, so each flow's first step starts from the state the old first step had.
  - `doneRun` and `doneTip` are now "two" and its tip. The first scenario asserts that run is done and that origin holds its tip, so the pruned scenario's "records nothing" holds, and so does the closing "recorded again" scenario.
  - The beam member flow lands "member" straight on a beam pushed with `-u`, with no earlier refusal standing.
  - The failed hand-over step (lines 622-654) depends on no state from a removed scenario.
  
  Correct.

**Findings**
None in this lens. Every changed function and branch gives the same result as the code it replaced on the inputs above, and no error is swallowed or reported wrongly.

**Tool calls**
- Read parentpush_integration_test.go lines 570-660, the failed hand-over step and the start of the beam flow, because the manifest held only lines 36-570 of the post-change file.
- Read subjects.go lines 60-72, to confirm the plan case keeps its `continue`; and the `newRunsFixture` / `newRegisteredRunsFixture` setup in runshub_helper_test.go, for the copy each split flow starts from. Neither was in the manifest.

I created no throwaway repositories.
