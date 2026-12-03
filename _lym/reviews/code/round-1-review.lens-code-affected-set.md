```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. I traced everything outside the changed lines that the diff's changes force.

**Per change, the set found and whether it is covered**

1. **The verbs now get `loggedInAccountEnv`, so each subtest has a fresh `HOME` and `XDG_STATE_HOME`.**
   - `loggedInAccountEnv` (`smoke_helpers_test.go:65-76`): its contract already describes this use. Covered.
   - `smoke_driverstrand_test.go:203`: the same pattern as precedent; unchanged. Covered.
   - The test-isolation rule (`pattern/PATTERN-test-isolation.md:76-78`, "a test that sets the variable itself wins"): the state directory is a `t.TempDir` under the run directory, so the operator's per-user state stays untouched. Covered.
   - `holdDiscussionWriteRunning`'s doc and the file header (`smoke_recordseedresume_test.go:1-3, 25-28`): both stay true now that the launch reaches shuttle's startup window. Covered.
   - Cleanup ordering: the fixture's `t.TempDir` cleanup is registered before `registerBootstrapTeardown`'s kills. The later `TempDir` calls register no new cleanup, so the temp home outlives the driver kill. Covered.
2. **`runVerb` replaces `runLymVerb` in this test.**
   - `runLymVerb` keeps its other callers in `jacquardrecord_integration_test.go:100,131,169,209,227,231`. All of them run against the bad-reed fixture and stop at reed Up before any launch, so the host's account registry cannot affect them. Covered, nothing left wrong.
   - `lymVerbTimeout`'s doc comment (`smoke_helpers_test.go:250`) says it "bounds each lym verb runLymVerb runs". The new closure (`smoke_recordseedresume_test.go:102`) also uses it, so the comment names a consumer list that is now incomplete. Not covered: finding F1.
3. **Rule documents and process checks**
   - `PATTERN.md` and `pattern/`: the directive declares no PATTERN changes, so there is nothing to land.
   - No stencil or spec is touched.
   - Commit 44764df0a has a `Root-Cause:` trailer that names the test's dependence on the host `HOME`, which is the defect the diff removes. It has no `Pattern-Departure:` or `Loosened-Check:` trailers, and none is needed. Covered.

**Findings**

- **F1**
  - severity: NIT
  - class: consistency
  - location: `internal/loomcli/smoke_helpers_test.go:250`
  - summary: `lymVerbTimeout`'s doc comment names `runLymVerb` as the only verb runner it bounds. The diff adds a second consumer, the `runVerb` closure, so the sentence is now an incomplete consumer list.
  - evidence: `smoke_helpers_test.go:250` and `smoke_recordseedresume_test.go:102`
  - fix: reword the comment so it names no consumer, for example "lymVerbTimeout bounds each lym verb a smoke test runs as a subprocess."

**Tool calls**

1. A grep of `pattern/` test files for HOME/account rules, plus repo-wide references to `lymVerbTimeout` and `runLymVerb`. The pattern rule text and the full reference set were not in my context.
2. A read of `jacquardrecord_integration_test.go:85-180` and `pattern/PATTERN-test-isolation.md:70-82`. These hold the other `runLymVerb` `start` callers and the isolation rule's `XDG_STATE_HOME` clause.

I created no throwaway repositories.
