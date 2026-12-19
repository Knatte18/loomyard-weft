```yaml
lens: bound-breaker
outcome: reported
```

Lens: bound-breaker. I attacked the claims and bounds the record states.

**Claims attacked**

- D11, `splitPatterns` hands each `-pkg` value to `go list` unchanged, so the patterns need `./`: held (`cmd/testtiming/splice.go:23`).
- D11, `requireSameTags` refuses any tag set but the header's `integration,tmux`, before measuring: held (`splice.go:34`, `redundancy.go:225`, `docs/benchmarks/test-redundancy.md:3`).
- D11, the run judges tier0 tests only: held. `tierSelection` returns `"0"` when no tag names a tier (`cmd/testtiming/main.go:220`).
- D11, the tier1 flows show under the no-coverage list as skipped: held. `notJudgedReason` returns `ReasonSkipped` for a skipped test (`internal/testcover/verdict.go:111`).
- D11, the stderr line `redundancy: <pkg> (<n> tests)` is the evidence the run reached each package: held. It prints only for a package with more than 0 tests (`redundancy.go:274`), and `webstercore` will have tier0 rows.
- D11, the command runs inside a run session: held. The hub's `refuse_raw` is `["go test"]` only (`_bolt/_lym/config/gate.yaml:3`).
- D9, with no tier1 baseline, the gate judges a tier1 run against the tier2 baseline: held. tier2 `covers: [0, 1]` (`gate.yaml:38`), and `baselineOf` takes the lowest covering tier (`internal/gatecli/ratchet.go:92`).
- D9, `--slug test-cut-webster` keeps out other worktrees' records: held. `reportKeeps` filters on slug before `latest` is built (`internal/gatecli/report.go:177`, `:269`, `:328`).
- D3 and D9, the cost read "right after" a whole-package call is that call's figure: broken (finding 2).
- D3, `MasterHandle`'s one production filler is `*shuttleengine.Run`: held. The only `StartMaster` implementations are the two `runnerMasterStarter` types (`internal/webstercli/cli.go:190`, `internal/loomcli/cli.go:266`).
- D5, the run-level flow drives a run through `realMasterStarter` over a real `shuttleengine.Runner` "across its batches and its gate": broken (finding 1).
- D4, `internal/hubforge` imports `websterengine`: held (`go list -deps ./internal/hubforge`).
- D4, once the four named internal tier1 tests are gone, no test but the wrapper's boundary tests calls `gitwrapNewScratchRepo`: broken (finding 3).

**Findings**

1. **BLOCKING, design, `_lym/discussion/decision-record.md#D5`.** The run-level flow cannot run a Master "across its batches and its gate" without the very stand-ins D3 bars from new tests.
   - Today `realMasterStarter`'s runner is built over `shuttlefake.Reed` and `shuttlefake.EngineSet` (`internal/websterengine/runlevel_test.go:328`). It only reaches the Start refusals before any spawn (`TestRun_RefusesBeforeSpawn`, tier0).
   - The inventory lists `shuttlefake.Engine` and `shuttlefake.Reed` as stand-ins for `claudeengine` and `reedengine` (`docs/research/no-fake-other-modules/webster-shed.md:10-11`).
   - The recorded LLM stand-in that would let a real runner drive a Master "does not exist yet" (`docs/research/no-fake-other-modules.md:25`). `llmkit` is used only by tier3 smoke tests.
   - Batches begin only when a Master agent calls the webster verbs. So the flow either adds a new test on `shuttlefake`, which `PATTERN-test-stand-ins` "No change adds a stand-in this rule forbids" bars and D3's list and its criterion leave unnamed, or it stops at spawn.
   - The rule "an outcome that runner cannot reach without an LLM goes to a core row" then covers every post-spawn outcome. The flow as described is a deferred research question.
   - Fix: state that, with no LLM stand-in, the run-level flow covers only what a real runner reaches before or at spawn, and that the post-spawn run outcomes go to core rows. Add `shuttlefake.Engine` and `shuttlefake.Reed` to D3's and the criterion's list of stand-ins no new test uses.

2. **MEDIUM, design, `_lym/discussion/decision-record.md#D3`, also D9.** A carried gate call records no package cost, so the "read right after the call" can show an older record of the same slug.
   - `reportCarried` writes a record with `Carried: true` and no `PackageCosts` (`internal/gatecli/run.go:745`), and `latest` takes the newest record that has costs (`report.go:328-331`).
   - Counterexample: on the final tree, after card-verify has already run tier0 green, D3's whole-package tier0 call is carried. The read then returns an earlier tier0 record of this slug, possibly from a pre-cut tree, and the criterion's 0 is unproven.
   - D9's merge-base "before" call can likewise be carried by a green ancestor.
   - D9 names the call's start time and test count as evidence, which would expose the mismatch, but it names no way to get a real run. D3 and the fifth acceptance criterion name no evidence at all.
   - `lym gate test --no-carry` exists, is not one of the cost-changing flags (`internal/gatecli/emptytier.go:32`), and also forces `-count=1` over tier0's `test_cache: true` (`gate.yaml:13`; `internal/gateslot/template.yaml:26`).
   - Fix: prescribe `--no-carry` for every measuring call in D3 and D9, and in D3 and its criterion name the check that `latest.measured` matches the call's start time.

3. **MEDIUM, consistency, `_lym/discussion/decision-record.md#D4`.** D4's list of internal tier1 tests leaves out `internal/websterengine/auditseverity_test.go`.
   - That file is `package websterengine`, tier1 (`tiergate.Require(t, 1)` at :22 and :156), and calls `gitwrapNewScratchRepo` (:23, two call sites).
   - So D4's claim that "no test but the wrapper's boundary tests calls `gitwrapNewScratchRepo`" fails, and the D4 criterion's "no other fixture builder" has no stated fate for this file. Its rule, violation classification over tracked or ignored paths, is in D2's move list.
   - Fix: state the fate as a rule over every `package websterengine` tier1 test outside `gitwrap_test.go` and `gitwrap_unix_test.go`, instead of a list, or add the file to the list.

Outside my lens: D10, the `## PATTERN changes` bullet, its acceptance criterion and the second open risk still add `PATTERN-webster-core`, which the parent's added entry "No PATTERN entry of its own for the webster cut" rules out.

**Tool calls**

- Grep of `lym config gate` for `covers`, of `MasterHandle` implementers, and of `notJudgedReason`: to check the tier fallback, the "one production filler" claim and the skipped-reason claim, none of which the manifest covered.
- Grep of `gateslot/template.yaml` and the internal tree for `covers`: the config verb gave no output, so I looked for where `covers` and `test_cache` are defined.
- Grep of the hub `gate.yaml` for `test_cache`, `covers` and `carry`: to find the hub's real tier settings.
- `gate.yaml` lines 1-42: to confirm tier0's `test_cache`, the tiers' `covers` and `refuse_raw`.

I created no throwaway repository.
