```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each thing the diff changes, I looked for what reads or describes it outside the changed lines, and checked whether the diff leaves any of it wrong.

**Per change: the affected set I found, covered or not**

1. **Deleted `internal/tendercli/pauseintents_test.go` and its `TestPauseIntentEntries`.**
   - Go code: no file outside `cli_test.go` uses `writeBattenRecord`, `pausedWithIntent`, `pausedNoIntent` or `setLiveEntries`. The helpers now sit in `cli_test.go:105-120`. Covered.
   - Docs: `docs/research/no-fake-other-modules/shuttle-reed.md:194` names `pauseintents_test.go` among its sites of hand-written batten JSON. That is a dated study's row, and the diff does not act on its "goes" plan, so `PATTERN-research-preamble` asks for no preamble change. Not left wrong.
   - The diff touches no `PATTERN.md` or `pattern/` text about it.
2. **Removed `TestStatus_PrintsOutstandingFailedPushes`, `TestPause_AnAlreadyPausedSlugAnswersAlreadyPausedAndKeepsItsEntry`, `TestPausePair_PausesTheSlugOnceUnderTheDefaultCaller` and `TestNewShuttlePair_TellsTheHubsPauseGeometry`.**
   - Their names appear only in measurement data under `docs/research/speed/**`: `tests.tsv`, `calls.tsv` and `redundant/*.json`. Those are dated runs, which the prose rule exempts as measurement reports. Not left wrong.
3. **The package's test count drops from 15 to 10 top-level tests, and from 454 to 412 processes and git calls.**
   - `docs/benchmarks/test-package-cost-ranking.md:69` still shows `454 | 454 | … | 15`. It is a measurement report of one run, so it is exempt.
   - The test-count baseline is the merge base's count, so a drop needs no `lym gate baseline raise`. Covered.
4. **The only parallel test is gone, and the file header now says no test calls `t.Parallel`.**
   - `PATTERN-test-speed`, "Tests run in parallel", wants a test that skips `t.Parallel` to name the process-wide state it touches, at the test or once atop its file.
   - `cli_test.go:10` names it: the strand-name variable or the process-wide network gate. Every top-level test in the file sets `agentname.StrandNameEnv` (`:204`, `:566`, `:768`). Covered.
5. **The network-gate rows now run on the test's shared hub, and the local `setLive` closure became the package helper `setLiveEntries`.**
   - Callers are only inside `cli_test.go`.
   - `PATTERN-test-isolation` holds: fixtures still come from `hubforge`, and the helper is in a `_test.go` file, as `PATTERN-test-only-code` wants. Covered.
6. **Package docs.** `internal/tendercli/doc.go` says nothing about the tests. `testmain_test.go:1-2` describes "the hub-backed integration tests" in general terms, so it stays accurate. Covered.
7. **Commit message.** Commit `4ae5afbc` carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. None is needed: the diff departs from no PATTERN entry, fixes no bug, and every moved assertion keeps its exact comparisons. No stencil changes, and the directive declares no PATTERN changes. Covered.

**Findings:** none.

**Tool calls**
1. A grep for the removed test names, the deleted file name and the moved helpers across the repository, to find references outside the files I had already read.
2. A grep of `doc.go`, `testmain_test.go` and tracked docs and configs naming `tendercli`. Its git pathspec failed, so it only covered the two Go files.
3. A `git grep` of tracked `.md`, `.yaml` and `.json` files naming `tendercli`, the corrected version of call 2's doc search.

No throwaway repositories created.
