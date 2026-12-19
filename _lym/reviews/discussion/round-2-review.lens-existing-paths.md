```yaml
lens: existing-paths
outcome: reported
```

Task: existing-paths lens review of the test-cut-cli-misc decision record, round 2.

**Paths traced, per decision**

- D5/D6 keep markers → `internal/testcover/keep.go#ScanKeeps`. It is read by `cmd/testtiming/redundancy.go:229-236`, and `judgePackage` at `:105`, `:124-127`. **Survives.** One keep line above the folded table maps one reason to one top-level test, and a keep changes only the report's Kept list, never the classification (`redundancy.go:80`).
- Added-after-Discussion redundancy command → the `-out` default is `docs/benchmarks/test-redundancy.md` (`cmd/testtiming/main.go:146`, `redundancy.go:20`), which is spliced and written at `redundancy.go:285-292`. **Breaks D8**, which keeps that file as it is.
- Added-after-Discussion redundancy command → `-tags integration,tmux` goes to `tierSelection` (`cmd/testtiming/main.go:220-231`), and `LYM_TEST_TIER` reaches `tiergate.Require`. **Breaks.** It selects tier0 alone, so every tier1 test and flow is skipped in the report the record calls its proof.
- D6 fold → `t.Setenv`/`t.Chdir` in fold-set tests (`main_test.go:46,65`, `exitcode_test.go:38,106,136`) and the run() global flag state (`exitcode_test.go:43`). **Survives** if the folded table is serial. The parallel tests of the set lose `t.Parallel`; that is a cost, not a broken result.
- D6/D8 guard allowlists keyed on `cmd/lym/*_test.go` paths (`tierpurity_test.go:38-50`, `hermeticenv_test.go:31`, `llmtier_test.go:42`) → none is keyed on a fold-set file. **Survives**, and D8's allowlist bullet covers any that is.
- D7 `latest` → `report.go:328-332` sets `Measured` to `record.Start` only for records holding `PackageCosts`, and `packageCostRows` (`:526-537`) emits a tier row for any `latest` key even with no baseline. **Survives** for the before call. For the after call, see finding 3.
- D8 ratchet / daemonwakeups lists → D2 adds new files and shrinks listed ones, and D8 lowers or follows the entries. **Survives.**
- Constraints, `test-growth-guard` count → a fold lowers it. **Survives.**

**Findings**

1. **MEDIUM**, decision. Location: `_lym/discussion/decision-record.md:207`, the Added after Discussion entry, against D8 at `:201`.
   - Summary: the prescribed `go run ./cmd/testtiming -redundancy -tags integration,tmux -pkg ./<package>` runs with no `-out`, so each run rewrites `docs/benchmarks/test-redundancy.md` by splicing the package's section in. D8 says that file stays as it is, and the record never mentions the write.
   - Evidence: `cmd/testtiming/main.go:146` (`out` defaults to `defaultRedundancyOut`), `cmd/testtiming/redundancy.go:20` and `:285-292` (`os.WriteFile(outPath, …)`), and the doc header at `docs/benchmarks/test-redundancy.md:3`.
   - Fix: the parent amends the entry to pass `-out` with a `.scratch/` path, or D8 accepts the spliced sections.

2. **MEDIUM**, decision. Location: `_lym/discussion/decision-record.md:207`.
   - Summary: `-tags integration,tmux` names no tier, so testtiming sets `LYM_TEST_TIER=0` and every `tiergate.Require(t, 1)` test skips. The report never judges a tier1 narrow test, and no tier1 flow counts as covering a rule. So "the report run after the cut is the proof that no deleted test was the only holder of a rule" does not hold for any tier1 test the cut deletes, and the cut deletes many: farmserve's `_linux` integration files, and the beamcli, orchcli and driftengine tier1 files.
   - Evidence: `cmd/testtiming/main.go:218-231` (tags that name no tier select `"0"`), `:253-258` (exports `LYM_TEST_TIER`), and `internal/testkit/tiergate/tiergate.go:1-8`.
   - Fix: the parent amends the command to `-tags tier0,tier1` with a scratch `-out`. Splicing into the existing doc under other tags is refused (`cmd/testtiming/splice.go:39-40`). Without that amendment, the record states that tier1 deletions rest on D5's per-test list alone.

3. **LOW**, consistency. Location: `_lym/discussion/decision-record.md:182` (D7).
   - Summary: only the before call is stated as `--no-carry`. An after call whose tier1 pass is carried writes no `PackageCosts`, so `latest.measured` predates the call and no after figure exists, though D7's check would catch it.
   - Evidence: `internal/gatecli/report.go:328-332`, where `latest` comes only from a record's `PackageCosts`.
   - Fix: state that the after call also runs with `--no-carry`.

**Tool calls**

1. grep of keep readers in `cmd/testtiming` and `testcover`, and of guard allowlists keyed on test files: needed to find readers of the keep marker and file-keyed allowlists the context lacked.
2. `cmd/testtiming/redundancy.go` spans: how the redundancy report reads keeps and where it writes, which the context lacked.
3. `requireSameTags`, the testtiming flags, the doc header and the tiergate location: the output path, the tag check and the tier selection, which the context lacked.
4. `tiergate` package grep: where the tier selection comes from.
5. `tiergate.go` header and testtiming's tag→env grep: confirms the env-var tier selection.
6. `cmd/testtiming/main.go:215-264`: `tierSelection`'s handling of tags that name no tier.

I created no throwaway repository.
