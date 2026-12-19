```yaml
lens: interactions
outcome: reported
```

Interactions lens on the decision record and support log of test-cut-shuttle: checking which decisions act on the same state and whether one undoes another.

**Findings**

1. **BLOCKING — D2 vs D3 and D3's acceptance criterion: most of D2's root-package rule moves are inside the functions the completion-signal tripwire pins.**
   - `completionsignal_enforcement_test.go` keys its audited sets by enclosing function name and marker set. It counts `Errorf` returns as well as `OutcomeDied`, `OutcomeTimeout` and `verdict*` returns.
   - Its audited keys include:
     - startup: `awaitStartup` and `classifyStartupWindow`
     - gated boundary: `handleGatedBoundary`
     - attach disposition: `dispositionCandidate` and `leftoverThenAgeVerdict`
     - wait: `pollEventsTick`, `checkLivenessTick` and `expiredTurnEnd`
     - usage-limit relaunch: `relaunchUnderAccount` and `RelaunchUnderAccount`
   - D2 lists startup, gate, attach disposition, usage-limit switch or relaunch, and wait classification as rules to extract. Pulling any decision out of those functions moves or adds counted returns.
   - D3's acceptance criterion says the audited site sets are not edited. So a plan that follows D2 for those families breaks D3, and one that follows D3 cannot do most of D2.
   - The record must settle which wins. Either drop those families from D2 and fold their tests only, or let D2 extract them while the card updates the audited sets, with a reader confirming each moved site. The second needs D3 and its criterion rewritten.

2. **MEDIUM — D3: the list of scanned files is incomplete.**
   - The record names only `wait.go`, `attach.go` and `stop.go`.
   - `completionSignalScannedFiles` also holds `apierrorretry.go`, `accountrelaunch.go` and `brokered.go`.
   - D2's usage-limit rule lives in `accountrelaunch.go`. A plan writer trusting D3's list would see no conflict there.

3. **MEDIUM — D1's acceptance criterion vs D1/D2's "fold only" for `bashlookup`.**
   - The criterion requires fewer test lines and fewer top-level tests in every package, `bashlookup` included.
   - `bashlookup` has only `TestIsReadOnlyLookup` and `TestLineRangeFile`, two distinct behaviours, plus `TestMain`.
   - Merging them to meet the count goes against the test-economy rule that tests exist per behaviour. D1 calls it fold-only, and D2 has a "keeps its code" case.
   - The criterion should accept "no change" for a package with nothing to fold.

4. **MEDIUM — D6 vs D4's bound and the stand-ins constraint.**
   - D6 deletes tests that re-check `internal/tenting`'s probes or `internal/shellguard`'s rows, and keeps "the shuttle decision over that package's answer" as a row. That row has to be fed a hand-built answer from another module.
   - D4's bound and the Constraints say no new kind of stand-in, and `PATTERN-test-stand-ins` forbids hand-writing another module's output.
   - Concretely, `TestCheckStart_RefusesATentThatCanReadCredentials` runs the real `tenting.Confinement.Check` today. Replacing it with a row over a built probe result adds a stand-in kind.
   - D2's tables over read reed facts raise the same tension, which the inventory lists as an open question for the operator.
   - The record should say what feeds those rows, or keep such decisions in flows over the real lower module.

5. **LOW — D5's `tier1` hook tables vs D5's acceptance criterion on processes.**
   - A table that runs "every rendered hook command" under `sh` may run more commands than the narrow tests did today.
   - That can push the `tier1` process count above the before figure (82 for Claude, 26 for Codex), which the criterion caps.
   - Either bound the table to the commands the replaced tests ran, or let the criterion allow a stated rise.

6. **LOW — D6: "Kept" vs "Deleted" for recordings.**
   - "Kept" covers every recording that names its source.
   - The inventory lists `turnprogress/*.jsonl`, `pane-placeholder-styled.txt` and similar files as recorded but without source lines.
   - D6 does not say whether those are kept or deletable once nothing reads them.

**Pairs checked**
- D2 × D3, the shared rule functions and audited sites: broken (finding 1).
- D2 × D3 on the scanned file set: broken (finding 2).
- D1 × D1/D2's acceptance criterion for `bashlookup`: broken (finding 3).
- D6 × D4's bound and the stand-ins constraint: broken (finding 4).
- D5 × D7 and D5's acceptance criterion on `tier1` processes: at risk (finding 5).
- D6 Kept × D6 Deleted on recordings and fixtures: ambiguous (finding 6).
- D4 × D6, folding fakes and deleting unused helpers: held.
- D4 × D5, flows built on the rig: held. The corpus flow uses `testkit/shuttlefake`, which is out of scope but untouched.
- D4/D6 × D8, removed fake types and the inventory rows: held. D8 updates the rows that name them.
- D2 × D5, rows plus flows over the extracted functions: held, once finding 1 is settled.
- D3 × D6, enforcement tests kept: held.
- D7 × the Constraints baselines: held. Baselines are null today, so "no baseline raised" can't be broken.
- The open risk × D4/D6 on `fixture_test.go` and the tent test files: held, since it is raised to the parent.

**Tool calls**
- Grepped `internal/shuttleengine/completionsignal_enforcement_test.go`'s structure. My context had only the pattern's summary, not how the sites are keyed or which files are scanned.
- Listed `bashlookup`'s test functions and the audited function keys. My context had only a function count and no audited key names.
