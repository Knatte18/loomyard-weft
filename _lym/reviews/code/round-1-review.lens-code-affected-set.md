```yaml
lens: code-affected-set
outcome: reported
```

Task: review the diff's affected set as the code-affected-set fork.

**Per change, the set found and whether it is covered**

1. Five top-level tests become `TestAgentPolicy_ATaskSessionInAHub` with four steps (`internal/tenting/agentpolicy_hub_linux_test.go`).
   - The stale reference is `pattern/PATTERN-tent-git-writes.md:132`, under "The grants", which still names `TestAgentPolicy_ATaskSessionWritesItsIndexAndNoRefOfEitherStore`. **Not covered.**
   - No other doc, stencil, fixture or test anywhere in the repository names any of the five old test names: not the other `pattern/` files, `PATTERN.md`, the tracked `_lym` files outside `reviews/`, or the hub's gate config in `_bolt/_lym/config`. Covered.
   - The file header (lines 1–6) still describes the pins the file holds: read and write scope, the stores, the private /tmp and home, nested code, the rm wrapper and bash on a socket. Covered.
   - The shared helpers `confineTaskStart`, `writeTestFile` and `agentCacheUnder` (`tenting_test.go:715`) are still called and their signatures are unchanged. Covered.
   - `docs/benchmarks/test-package-cost-ranking.md:76` has a row for `internal/tenting`, but it is a measurement report, so the rubric exempts it. No finding.
2. The go language row is now set for every step.
   - This changes what every step sees. Per `agentcache.go:86-115`, the row only adds tent env settings (`RowTentSettings`); it does not add grants, so the probed path sets in step 1 are unaffected. Covered.
3. The index check now commits `tracked.txt` after the session starts instead of before. The only readers are the step's own assertions. Covered.
4. Commit message `7c0cb37`: it has no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed for a test-only fold. Its claims (one test, ordered steps, a failed step ends it, scope and refs checks share one step) match the diff. Covered.
5. Declared PATTERN changes: the directive declares none. Stencil wording: the diff changes no stencil. Nothing to check.

**Findings**

- **MEDIUM, consistency**, `pattern/PATTERN-tent-git-writes.md:132`: the "Held by" list for the rule in "The grants" names `TestAgentPolicy_ATaskSessionWritesItsIndexAndNoRefOfEitherStore`, which the diff deletes.
  - The rule's held-by claim now points at a test that does not exist.
  - No guard test checks held-by names, so the gate missed it: the only `Held by` hit in a Go test is an unrelated error message at `internal/creelengine/fallback_test.go:46`.
  - Fix: name `TestAgentPolicy_ATaskSessionInAHub` in `internal/tenting/agentpolicy_hub_linux_test.go`; its step `ReadsTheHubAndWritesItsWorktreeAndIndexAlone` now holds the update-ref refusal and the index write.
  - Evidence: `pattern/PATTERN-tent-git-writes.md:130-132`, and the deletion at diff lines 92–95.

No throwaway repositories created.

Tool calls:
1. Searched the tracked `_lym`, the `_bolt` gate config, other mentions of the test file name and the context of the PATTERN reference. My context's earlier grep had left out `_lym` and the config.
2. Read the benchmark doc's tenting row and searched for a held-by checker test, to settle whether the doc is a measurement report and whether a guard catches stale names.
