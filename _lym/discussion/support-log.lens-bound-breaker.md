```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker review of the decision record's claims and bounds for test-cut-shuttle.

**Findings**

1. **BLOCKING. D3, and the D3 and D2 acceptance criteria: the completion-signal scan breaks the D2 rule moves.**
   - The scan covers six files, not three. `completionSignalScannedFiles` is `wait.go`, `attach.go`, `stop.go`, `apierrorretry.go`, `accountrelaunch.go` and `brokered.go`.
   - It counts every `Errorf` return as well as `Outcome*`/`verdict*` returns, and keys each count by the function that holds it.
   - Audited keys include `dispositionCandidate [verdictRespawnEligible]`, `leftoverThenAgeVerdict [...]`, `awaitStartup [...]`, `classifyStartupWindow [OutcomeDied]`, `checkLivenessTick [...]`, `Wait [Errorf]`, `relaunchUnderAccount [Errorf]` and `RelaunchUnderAccount [Errorf]`.
   - D2 names exactly the families those functions hold: attach disposition, startup state, wait classification and usage-limit relaunch.
   - Counterexample: extract the attach disposition into a pure function over read facts. Its verdict returns then move out of `dispositionCandidate` and `leftoverThenAgeVerdict`, or into a new function. The scan fails, yet the criterion says the test "passes unchanged, and its audited site sets are not edited".
   - D3 also says "no new negative-verdict return site is added". Any extracted function that returns an `Errorf` or a verdict counts as one.
   - So either D2 leaves those families' code alone, or D3 lets the audited map be re-keyed with a reviewed diff. The record states neither.

2. **MEDIUM. Constraints (`PATTERN-file-length`): `wait.go` is already over the limit.**
   - `wait.go` is 2153 lines and is listed in the ratchet at 2153 (`cmd/lym/filelength_test.go`).
   - The record says a grown file "stays within 1000 lines" and a ratchet-listed one does not grow. D3 keeps the verdict sites in `wait.go`, but D2 does not say where the new pure functions go.
   - A plan that puts the wait-classification function beside its caller in `wait.go` fails the ratchet. Either name new files for the moved rules, or say that the ratchet entry is lowered when `wait.go` shrinks.

3. **MEDIUM. D1 acceptance: the `bashlookup` criterion contradicts "fold only".**
   - The criterion requires fewer test lines and fewer top-level tests in every package, `bashlookup` included.
   - `bashlookup` has two tests, and `TestIsReadOnlyLookup` is already a table. The only way to meet the criterion is to merge two unrelated behaviours (`TestLineRangeFile` into the lookup table), which test economy does not ask for.
   - Exempt `bashlookup`, or say "no more than".

4. **MEDIUM. D5: corpus cases taken from narrow tests break the stand-in bound in D4.**
   - D5 has the corpus replay "taking the cases of the narrow parser and classifier tests it covers". Those cases are hand-written inline lines (inventory: "Hand-written, or with nothing to show they were recorded").
   - Putting them into `testdata/corpus/` as new cases adds unsourced content to a recording. `PATTERN-test-stand-ins` forbids that ("writes no new content into one"), and it breaks D4's "no new kind of stand-in" in substance.
   - Say instead that a narrow test is deleted only when an existing recorded corpus case already covers its rule. Otherwise its case becomes a row over the parser, keeping the inline line it already has.

5. **MEDIUM. D7 and Constraints: the "before" process figures are not merge-base measurements.**
   - The figures come from the `latest` row of `package_costs`, with `baseline: null`. That row is the newest run of that package on this machine in any worktree, not a run at `215fa5d7b`.
   - The after figure "from a whole-package `tier1` run's `package_costs`" can likewise be another branch's run. One example is `tent-policy-agent-cache` adding tests to the same package.
   - The criterion "process count not above its before figure" then compares two runs from unknown sources.
   - Name the source of each figure: the run's own `finalize` call (`lym gate report --slug test-cut-shuttle`) for after, and a measured run at the merge base for before.

6. **LOW. D5 and acceptance: the process-count claim misses the in-process probes.**
   - `costkit` counts processes the kits start through `execkit`. Processes that the code under test starts outside git go uncounted (`PATTERN-test-speed`).
   - The root package shows 0 `tier1` processes, yet its `tier1` test drives the real `tenting.Confinement.Check` probe. So "processes" does not measure every process the hook tables spawn. This is stated as a bound nowhere.

7. **LOW. Constraints: the top-level test counts include `TestMain`.**
   - `grep '^func Test'` counts `TestMain` (`bashlookup` "3" means 2 tests plus `TestMain`). The before and after counts stay comparable only if the after count uses the same command.
   - Say so in the record, or count `tiergate.Require` calls instead.

**Claims attacked**

- No package spawns git in any tier: **held**. `tier1` `git_calls` is 0 for all four packages.
- D3, the scan covers three files and the sites stay untouched while D2 moves rules: **broken** (finding 1).
- D3, the helper names are kept as `PATTERN-shuttle-provider-seam` names them: **held**.
- D4, no new stand-in kind: **broken by D5's corpus wording** (finding 4).
- D6, `codexengine`'s guard-coverage check is kept: **held**. `TestInstalledGuards_CoverEveryRow` exists in `codexengine/guards_test.go`.
- D6, every recording stays read at `tier0`: **held** as stated.
- D7 and Constraints, the before figures are at the merge base: **broken** (finding 5).
- Constraint `PATTERN-file-length`: **at risk** (finding 2).
- D1 criterion across all four packages: **broken** for `bashlookup` (finding 3).
- `tier1` process count not above before: **weak** (findings 5 and 6).
- The open risk on `tent-policy-agent-cache`: **held**. It is correctly routed to the parent.

**Tool calls**

1. Grepped `completionsignal_enforcement_test.go` for its scanned files and keys. My context had only the pattern's summary naming three files.
2. Read the audited verdict map and production file lengths. I needed the per-function keys and file sizes to test D2 against D3.
3. Grepped `cmd/lym` for `wait.go` in the file-length ratchet. I needed to know whether `wait.go` is ratchet-listed.
