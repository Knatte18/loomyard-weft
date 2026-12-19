```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens: I attacked each claim, bound and ordering promise the record states, building a counterexample where I could.

**Claims attacked**
- D11, a `-pkg` run rewrites only the named packages' sections: **broken.** The run refuses because of the tags.
- D11, the `-pkg` spelling `internal/websterengine` with no leading `./`: **broken.** A `go` package pattern needs the `./` form.
- D9, "newest cost" read from `lym gate report`'s `package_costs` is this run's figure: **broken.** The read is hub-wide and not limited to the task's slug.
- D9, neither package has a tier1 baseline, and the figures 1936/2149 against 1870/2322: **held.** `lym gate report` shows exactly these.
- D9, a tier1 run is judged against the tier2 baseline: **not verified.** I could not read the tier env in `gate.yaml` within my call budget.
- D3, `MasterHandle` is "an interface several modules fill": **broken.** Both fillers adapt the one module `shuttleengine.Runner`.
- D3, a nil `Git` runs real git: **held.** Doc of `Geometry.Git` at `internal/websterengine/geometry.go:89`.
- D4, `internal/hubforge` imports `internal/websterengine`: **held.** The import is transitive; `go list -deps` shows it.
- D4, one external rig replaces every scratch-repository builder of the engine bar tier2/tier3: **broken.** Internal tier1 tests of unexported code cannot reach an external rig.
- Constraints, `recoverbatch.go` and `runlevel.go` stand on the ratchet: **held.** Lines 53–54 of `cmd/lym/filelength_test.go` (1037, 1465).
- D4, the CLI's rig: **held.** Every `webstercli` test file is `package webstercli`, and `hubforge` does not depend on `webstercli`.

**Findings**

1. **BLOCKING · design · `decision-record.md` D11.**
   - **Summary:** `go run ./cmd/testtiming -redundancy -pkg …` refuses before it measures anything.
   - **Counterexample:** The report's header says it was made under the tags `integration,tmux`. This mode's default tags are `tier0,tier1,tier2`. `requireSameTags` therefore refuses, writes nothing, and tells you to rerun with `-tags integration,tmux` or delete the report.
   - **Why neither way out works:**
     - Rerunning with `-tags integration,tmux` selects tier0 alone, since `tierSelection` ignores tags that name no tier. The tier1 flows would then land in the report as skipped.
     - Deleting the report forces a whole-module rewrite, which the decision never states.
   - **Evidence:** `docs/benchmarks/test-redundancy.md:3`; `cmd/testtiming/splice.go:34-43`; `cmd/testtiming/redundancy.go:19,226-231`; `cmd/testtiming/main.go:217-228`.

2. **MEDIUM · design · `decision-record.md` D11.**
   - **Summary:** The `-pkg` packages are spelled `internal/websterengine` and so on.
   - **Problem:** `splitPatterns` hands each value to `go` exactly as written, and `go` reads a pattern without `./` as an import path, not a directory. The record's own background spells the form `-pkg ./internal/x,./internal/y`.
   - **Evidence:** `cmd/testtiming/splice.go:23-31`; `cmd/testtiming/main.go:63`.

3. **MEDIUM · design · `decision-record.md` D9.**
   - **Summary:** The "newest cost" in `package_costs` covers every run of the hub on this machine, not only this task's.
   - **Counterexample:** `baseline-stale-branch` touches `internal/webstercli`. A tier1 run of that package from its worktree, landing between this task's run and the read, becomes the newest cost the description quotes.
   - **Fix:** `lym gate report --slug test-cut-webster` filters the records to this task (I ran it; it returned `latest: null` for the tier2 rows). D9 names no such filter.
   - **Evidence:** the help text of `lym gate report` (`--slug`); `internal/gatecli/report.go:515-536`.

4. **MEDIUM · design · `decision-record.md` D3.**
   - **Summary:** The exemption D3 claims for the scripted master breaks.
   - **Counterexample:** Both production fillers of `MasterStarter`/`MasterHandle` are the same `runnerMasterStarter` adapter over `*shuttleengine.Runner`, one in `internal/webstercli/cli.go:190` and one in `internal/loomcli/cli.go:266`. A scripted `Wait()` returning a `shuttleengine.Result` therefore stands in for one module, `shuttleengine`. That is not the "interface many modules fill" exemption of `PATTERN-test-stand-ins`.
   - **Evidence:** `internal/websterengine/runlevel.go:93-105`; `pattern/PATTERN-test-stand-ins.md`, "What is not a stand-in".

5. **MEDIUM · design · `decision-record.md` D4, and its acceptance criterion.**
   - **Summary:** The engine's tier1 tests of the unexported real-git wrapper cannot move onto the external rig.
   - **Counterexample:** `TestRepositoryProbes` (it carries `//testtiming:keep` for the probes' own return values) and `TestOtherWorktrees` sit in internal `package websterengine`. They test the unexported `wrappedGit` over `gitkit` scratch repositories, and `reset_integration_test.go` and `verifygate_integration_test.go` likewise build with `gitkit.CommitFile`.
   - **Why D4 cannot hold:**
     - An internal test cannot import `hubforge`, because `hubforge` depends on `websterengine`.
     - So the rig cannot hold these tests.
     - A probe is I/O, so no `webstercore` row can hold it either.
     - D4's "replaces every … scratch-repository … builder bar those of the kept tier2 and tier3 tests" therefore contradicts D7's "not deleted until one does".
   - **Missing from the record:** which way this resolves, either new exports in `export_test.go` or exempting these tests from D4.
   - **Evidence:** `internal/websterengine/gitwrap.go:727`; `internal/websterengine/gitwrap_test.go:41,95`; the `go list -deps ./internal/hubforge` output.

No throwaway repositories created.

**Tool calls**
1. Listed each package's internal and external test files, the `MasterStarter` fillers in `webstercli` and the ratchet entries. The manifest lacked the test packages and the second filler.
2. Read the builders the engine's internal tier1 tests use, and checked whether `hubforge` depends on `webstercli`. Needed for the D4 cycle claim.
3. Read the declarations in `gitwrap.go` and the tests in `gitwrap_test.go`. Needed to confirm the wrapper is unexported and its tests are tier1.
4. Grepped the tier env in `internal/gateslot/template.yaml`. It came back empty, so the tier2-covers-tier1 claim stays unverified.
