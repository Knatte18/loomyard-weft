```yaml
lens: interactions
outcome: reported
```

Task: interactions-lens review of the round-2 decision record. Pairs I checked:

- Added entry "No PATTERN entry of its own" against D10, `## PATTERN changes`, the PATTERN acceptance criterion, open risk 2 and the auto-mode assumption: **broken** (finding 1).
- D3 (no new test on a stand-in) against D5's run-level flow over `realMasterStarter`: **broken** (finding 2).
- D3 against D5's verify-gate flow over `verifytree.Verify`: held.
- D3 against D6's CLI flows. The fix-plan, fix-verify and bracket verbs are folded onto the rig, but D3 and its criterion name only the engine's stand-ins: **broken** (finding 3).
- D3's tier0 `git_calls` read against D9's tier1 `git_calls` read. Both use the same `--slug` read of `package_costs`, but only D9 carries the evidence that the read is the call's own: **broken** (finding 4).
- D4 (one rig, wrapper builder kept) against D8 (cap on `hubforge` and `gitkit` call sites): held, since the cap is measured after the cut and counts the kept wrapper builder.
- D4 against D7 (an internal tier1 test is deleted only once a row or flow holds its rule): held.
- D2 (violation classification moves to the core) against D4's internal-test fates: held at the decision level.
- D1 (stdlib-only core, refusal words kept) against D7 (rows assert the kind and the way-forward verb, never the text) and the `Review:` criterion on moved words: held.
- D5/D6 (flows assert no message text) against D7 (wording tests deleted): held.
- D9 (cost rise handled by `lym gate baseline raise`) against D5/D6 (new tier1 flows over real git): held.
- D11 (tier0-only judgment, tier1 flows listed as skipped) against D7 and the criterion that no deleted test stays named: held. The report does not decide deletions; D7 and its review criterion do.
- D11's `-pkg` list against D1 (new `webstercore`): held; the splice inserts a section for a new package.
- Added entries for F1 and F2 against D11's and D3's text: held.
- Constraint `PATTERN-file-length` against D2's rule moves (they shrink `recoverbatch.go` and `runlevel.go`): held.
- Constraint on the `shedfake` and `envkit` API against D3's and D4's deletions: held. The constraint covers it.
- Plan-writer note "D9's before runs … in the first card" against the batch order "first the core with the engine's rule moves": held. The first card measures before it edits a test.

Findings:

1. **BLOCKING, consistency.** Location: `_lym/discussion/decision-record.md#D10`, plus `## PATTERN changes`, the PATTERN `Review:` acceptance criterion, open risk 2 and the auto-mode assumption.
   - Summary: the parent's added entry "No PATTERN entry of its own for the webster cut" says this task adds no `PATTERN-webster-core` entry and no other PATTERN entry. D10 still adds it with its background file, `## PATTERN changes` still declares it, and the criterion still reviews it. The plan writer follows D10 and adds the entry the parent ruled out.
   - Open risk 2 (concurrent test-cut entries nearing headroom) is settled by that entry. By the rubric, a settled risk is a consistency finding whose fix drops the line.
   - The auto-mode assumption still names D10 as a pick, and the support log's Q5 records the opposite answer.
   - Evidence: decision-record.md:183-191 (D10), :214-218 (added entry), :249 (open risk), :243 (assumption), :267 (criterion), :271-273 (`## PATTERN changes`); support-log.md:79 (Q5).
   - Fix: drop D10, the `PATTERN changes` bullet, the criterion and open risk 2. Re-point the assumption and Q5 at the added entry. Keep D8's cap, whose rationale stands without the entry.

2. **BLOCKING, design.** Location: `_lym/discussion/decision-record.md#D5`, the run-level bullet.
   - Summary: D5 drives a run "across its batches and its gate" through `realMasterStarter` over a real `shuttleengine.Runner`. Two problems follow:
     - The only such runner the package builds sits on `shuttlefake.Reed` and `shuttlefake.EngineSet(&shuttlefake.Engine{})`. The inventory classes these as stand-ins for `reedengine` and `claudeengine`, so the new flow is a new test on standing fakes, against D3's "no new test uses them" and the pattern's "No change adds a stand-in".
     - No recorded LLM stand-in exists, so no Master ever begins a batch. The flow cannot get past spawn, and the bullet's "a Master outcome that runner cannot reach … goes to a core row" sends the whole family to core rows while the bullet still promises a flow.
   - Evidence: internal/websterengine/runlevel_test.go:41-53, :328-329; docs/research/no-fake-other-modules/webster-shed.md:10-11, :27; docs/research/no-fake-other-modules.md:25 ("The LLM stand-in … does not exist yet").
   - Fix: state that the run level gets no tier1 flow until the LLM stand-in exists. Its post-spawn outcomes become core rows, and the pre-spawn refusals stay in the existing realMasterStarter tests as standing fakes. Alternatively, name the stand-in D5 rests on and justify it under the pattern.

3. **MEDIUM, design.** Location: `_lym/discussion/decision-record.md#D3` against D6, plus the fifth acceptance criterion.
   - Summary: D3's stand-in list and the criterion name only `websterengine` stand-ins. D6 folds the CLI's bracket, fix-plan and fix-verify tests onto its rig, and those tests run on the inventory's `webstercli` stand-ins: `verbsFakeMasterStarter`, `verbsDiedMaster`, the `failingInstructionFiles`, `reedUp` and `openFabric` error closures, and hand-written config, report and outcome text. Nothing in D3 or D6 bars a folded flow from carrying them into new flow tests.
   - Evidence: decision-record.md:65-74, :131-139, :257-258; webster-shed.md:42, :46, :48, :49.
   - Fix: extend D3 and the criterion to the CLI rows of the inventory, with the same standing-fakes rule.

4. **MEDIUM, consistency.** Location: `_lym/discussion/decision-record.md#D3`, its last sentences, against D9 and the fifth acceptance criterion.
   - Summary: D3's tier0 `git_calls` = 0 check reads `package_costs` latest "right after" a whole-package tier0 call on the final tree, but omits the evidence D9 requires: the call's test count and start time beside the figure.
     - On the final tree, earlier gates may already hold tier0 green, so the call is carried. A carried record has no `PackageCosts`, and `latest` then shows an older record of the slug, possibly from a pre-cut tree.
     - Neither D3 nor D9 names `lym gate test --no-carry`, which forces the run and leaves the ratchet on. `--no-carry` is not in `costFlags`.
   - Evidence: internal/gatecli/run.go:743-745 (`reportCarried` writes no costs); internal/gatecli/report.go:328-331 (latest by `record.Start`); internal/gatecli/ratchet.go:81-82 and internal/gatecli/emptytier.go:32-46 (ratchet on, `--no-carry` not a cost flag); `lym gate test --help` line 41.
   - Fix: in D3, D9 and both criteria, make each measuring call with `--no-carry`. In D3 and its criterion, require that the read figure's `measured` equals that call's start.

Tool calls: none.
