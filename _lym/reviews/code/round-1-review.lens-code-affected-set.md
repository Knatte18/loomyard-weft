```yaml
lens: code-affected-set
outcome: reported
```

Task: review the code-affected-set lens of commit db4600e17. I found nothing outside the touched lines that the diff leaves wrong.

**Per change, the set I found, and whether it is covered**

1. **`watchStop` no longer counts a derived halted as a stop once the child has been read** (`internal/dobbyengine/runwatch.go:309-323`).
   - `internal/dobbyengine/doc.go:519-522`, the run watch section of the package doc: the diff updates it, so covered.
   - `arbiterHoldsStop`'s doc and its switch (`runwatch.go:273-285`): these already exclude only paused, cancelling and cancelled, so they agree with the new rule. Covered.
   - The dedup in `watchRun` (`runwatch.go:200-202`): it compares the same fields, and its meaning is unchanged. Covered.
   - Readers of the "stops" level and the wording that describes it:
     - `internal/beamsetting/beamsetting.go:236` says "mails a line for each stop of the run".
     - `internal/dobbyengine/config.go:87` says the same.
     - `internal/dobbyengine/template.yaml:10` describes `run_watch`.
     - `contracts/orchrole/orch-role.md:91,149` says "A halted or paused batten run waits for you" and "A stop is … a halted run".

     None of these pins the derived state as the source of the stop. A halted child is still told through the child's own state, so none goes stale. Covered.
   - `internal/beamcli/dobbyrunwatch.go:2,47`, the arbiter's hold of "its child's halted stop": this keys on the child's state, so it is unaffected. Covered.
   - Tests: the two new rows sit in `TestRunWatch` (`runwatch_test.go:303-319`). The existing rows that expect `task: halted` lines (`:286-288`, `:299-301`) pair halted with a blocked child, which is still a stop, so they hold. Covered.

2. **`ChildStatusModified` is now read before `listing.Read` and the derivation** (`internal/battencli/dobbyreads.go:375-383`).
   - `RunView.ChildStatusModified`'s field doc (`internal/dobbyengine/passes.go:51-53`): updated by the diff. Covered.
   - `triggerFor` (`passes.go:512-514`): a write that lands during the listing is now dated after it. `ChildWrite` therefore fires on the next listing rather than this one. The dobby's watch on the child status directory wakes that next tick (`internal/beamcli/dobbypairanchor_test.go:116`), so nothing is lost. Covered.
   - `readWatchedRun` (`runwatch.go:231-249`) and its doc line "A child written after the run was listed": these match the new order. Covered.
   - `internal/beamcli/dobbypairanchor_test.go:104` asserts that `ChildStatusModified` is set for a pair under an anchor and zero for a broken pair. The moved read keeps the same pair path and `modTimeOf`, so the test still holds. Covered.
   - `DobbyRunsOf`'s contract doc (`dobbyreads.go:310-340`) names no read order and does not mention the child status time, so nothing is stale. Covered.
   - Error behaviour: the stat now runs before the skip for unreadable records. A stat error other than "file does not exist" fails the whole listing, as it did before for a readable run. No doc states otherwise. Covered.

3. **Repository rules, commit messages and declared PATTERN changes**
   - `PATTERN-file-length`: every touched file is under 1000 lines. `dobbyreads.go` is 970 lines, `doc.go` 830 and `runwatch.go` 389. The ratchet lists none of them (grep of `pattern/` found nothing). Covered.
   - `PATTERN-config-key-names`: no new config key is named. Covered.
   - Commit messages: db4600e17 carries a `Root-Cause:` trailer, and no `Pattern-Departure:` or `Loosened-Check:` is needed, since no existing test was loosened. Covered.
   - Declared PATTERN changes: my directive declares none, so there is nothing to land.
   - Stencil wording: no stencil is touched.

**Findings:** none.

One note outside my lens, for the correctness lens or the handler. When the pair is not on this machine, `Run` derives from origin's child record (`internal/pairteardown/runread.go:286`), while `ChildStatusModified` stats the local file. The new `passes.go:52-53` comment ("a child status still written at that time is the one Run was derived from") does not hold for that source.

Throwaway repositories created: none.

Tool calls:
1. Grep of the repository's docs, stencils and code for run-watch mentions: to find readers and descriptions of the stop rule outside the manifest.
2. Grep of the found docs for halted and stop wording, and of the tests that read `ChildStatusModified`: to check each member of the affected set.
3. Read of `internal/beamcli/dobbypairanchor_test.go:80-120`: to check the test that asserts the moved `ChildStatusModified` read.
4. Grep of `pattern/` and `internal/` for ratchet entries, `wc` of `doc.go` and the diff stat: to check `PATTERN-file-length`.
