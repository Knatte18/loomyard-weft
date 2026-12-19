```yaml
lens: bound-breaker
outcome: reported
```

My lens is bound-breaker: I attacked the record's claims and bounds with counterexamples.

**Claims attacked**

1. D6, that `--slug` does not filter `package_costs`: broken.
2. D6, that `--no-carry` starts the test binaries, so the run is `-count=1`: held. `internal/gatecli/doc.go:684` says every run of a `--no-carry` call runs with `-count=1`.
3. D6, that a package with no tier1 test starts no binary: held, by PATTERN-test-speed's `{test_targets}` rule.
4. D6, that `latest.measured`, `latest.host` and `latest.processes` exist: held. `measured` is the record's start (`internal/gatecli/report.go:501-505`, `328-333`; `testcost.go:28`).
5. D2 loomcli, that every candidate is settled and no loomcli production code changes: held for the named candidates. It misses the origin-record healing rule (see F-BB4).
6. D2 notice stamp, that the autonomy stamp is a lower package's own answer: broken.
7. D2, that `stepKindForBootstrapStage` stays in loomcli because of PATTERN-leaf-packages: held (`internal/loomcli/step.go:15`, which imports `shedverbs`).
8. D2 burler, the run-error precedence (seat not stopped first, requirements unmet only under a fan, only the catch-all returns empty): held (`review.go:278-290`, `fix.go:357-369`).
9. D2 burler, that a pure function can take the fork-audit error as a fact and keep today's order: broken.
10. D2 burler, that the result names "which read is due next" and the caller keeps today's order: broken in part.
11. D4 loomcli, that each single-case flow folds into the family whose hub shape it shares: broken.
12. D4 stencilpins step, "after a seed … pins equal the first seed's": broken for the flow's current state.
13. The parent's added entry: its redundancy command reaches the tier1 tests, and the report proves no deleted test was a rule's only holder. Broken.
14. D8, the `tiersleep_test.go` allowlist claim: not attacked, no counterexample built.

**Findings**

- **F-BB1 — MEDIUM, design, `_lym/discussion/decision-record.md#D6`.** D6 says "`--slug` does not filter it", and the Review: D6 bullet rests on that. The code does filter it.
  - Counterexample: `runReport` skips every record `reportKeeps` rejects before it fills `latest`. `reportKeeps` keeps only `record.Slug == slug`.
  - So `lym gate report --slug test-cut-loom-plan` shows only this run's newest cost per package.
  - The matching method still works, but the stated tool fact is false. The round-1 support log carries the same false premise.
  - Evidence: `internal/gatecli/report.go:177-178`, `269-270`, `328-333`.

- **F-BB2 — MEDIUM, design, `_lym/discussion/decision-record.md#D2` and `#D5`.** The notice stamp is not only orchcli's answer: loomcli chooses which seam stamps.
  - The driver seam calls `orchcli.NotifyParentHalt` (`internal/loomcli/drivewiring.go:207`), and so does the pre-push check (`internal/loomcli/prepush.go:207`). Both stamp the autonomy.
  - The verify-budget seam calls `orchcli.NotifyParent` with `loomcore.ParentNoticeLine` (`internal/loomcli/wiring.go:960`), which leaves it unstamped.
  - `notifystamp_integration_test.go:131-199` asserts that split per seam. orchcli's own tests (`internal/orchcli/notifyhalt_integration_test.go:66-127`) test only the stamp function.
  - D5's deletion class holds only "where the package under test adds no rule of its own over it", and here loomcli adds one. If the assertion goes, a seam switched to the unstamped call passes every kept test. The orch would then handle a halt under its own worktree's autonomy, not the run's.

- **F-BB3 — BLOCKING, design, `_lym/discussion/decision-record.md#D4`.** Three of the six named single-case flows share no family's hub shape. D4's fold rule gives them no home, and the stencilpins step's destination is undefined.
  - `resumerefusal_integration_test.go:41` and `brokerrun_integration_test.go:63` use `newWiredPairFixture`, which copies `providerlessHubRegistration` (`smoke_helpers_test.go:154-159`, `smoke_test.go:78`).
  - `smoke_prebootstrap_integration_test.go:68` uses `badReedUpRegistration` (`smoke_helpers_test.go:365-394`).
  - The family files use only `pairHubRegistration` and `beamHubRegistration`. A grep of `*family*_test.go` found neither the providerless nor the bad-reed template.
  - So "folds into the family whose hub shape it shares" has no target for those three flows. "The flow that holds the `smoke_prebootstrap` steps after the fold" names no flow. Only `lintfamily` got its own exception.

- **F-BB4 — MEDIUM, design, `_lym/discussion/decision-record.md#D4`.** The origin-record healing case loses its home.
  - The resumerefusal flow's second subtest pins that a bootstrap commits an origin record a crash left untracked. It enters through the unexported `c.wire` and `c.seedAndCommitBootstrap` (`resumerefusal_integration_test.go:68-99`).
  - Neither D2's candidate list nor D4 addresses it. D4 treats only `stencilpins` as an unexported-entry case.
  - Folding it into a family breaks D4's exported-surface criterion, and dropping it loses a case that guards run state. Its own comment says that left untracked, the record "would permanently fail `fabricengine.Clean`'s first Preflight precondition row" (line 36).

- **F-BB5 — MEDIUM, design, `_lym/discussion/decision-record.md#D2`.** The pure function cannot take the fork-audit error as an input fact without changing today's behaviour.
  - Today `auditFixRound` runs only once the fixer is done under a fix fan (`fix.go:371-385`). It logs each warning and sets `Forks` and `Warnings`.
  - A not-done fixer returns `base` with neither set and logs nothing.
  - Computing the audit before the function would log warnings and fill the fields for non-done fixers, which breaks D2's no-behaviour-change bound. The record does not say whether the function calls `auditFixRound` itself (`cluster.go:940`, which is pure apart from its inputs) or takes its result.
  - Review has the same ordering issue: `keepAssistReports` copies reports before the outcome check (`review.go:294`). So a not-done reviewer still gets its assists copied.
  - A single "which read is due next" value cannot say both "copy assists, then return" and "copy assists, then accept". D2's singular wording does not cover the two-read sequence.

- **F-BB6 — LOW, design, `_lym/discussion/decision-record.md#D4`.** The stencilpins step will find no pins in the pre-bootstrap flow as it stands.
  - The flow seeds its status through `seedAndCommitStatus`, which calls `loomshed.Seed` directly (`smoke_helpers_test.go:280-289`, `smoke_prebootstrap_integration_test.go:212`).
  - After that, every bootstrap's `loomshed.Seed` answers `ErrSeedExists`, so `writeStencilPins` never runs (`sharedbootstrap.go:149-176`).
  - "After a seed … asserts the pins equal the first seed's" then reads found=false. The step must first drop the status file and enter once through the bootstrap, and D4 does not say so.

- **F-BB7 — BLOCKING, decision, `_lym/discussion/decision-record.md#D5`, the `Added after Discussion` entry "Deletion goes by the redundancy report, one card per package".** The prescribed command measures only tier0 tests, and its "proof" claim contradicts PATTERN-test-speed.
  - `tierSelection` ignores tags that name no tier and falls back to tier0 (`cmd/testtiming/main.go:217-232`). So `-tags integration,tmux` sets `LYM_TEST_TIER=0`, while the default is `tier0,tier1,tier2` (`cmd/testtiming/redundancy.go:19`).
  - Every tier1 test then skips and lands in "no coverage". That covers loomcli's single-case flows and planglyph's eight tests, so the report names none of them, and the kept tier1 flows count as covering nothing.
  - The entry says the post-cut report "is the proof that no deleted test was the only holder of a rule". The PATTERN-test-speed background says the report "is evidence, not a verdict: coverage blocks do not see assertions". D5's "evidence, never a verdict" line and the support log's rejected alternative say the same.
  - Only the parent can settle this: correct the tags and restate the proof claim, or rule on the conflict. The writer can then reconcile D5's line.

Tool calls: 1 — `git log -S` for the healing test's history and a grep of `sharedbootstrap.go` for origin handling, since my context did not show whether the healing rule has history or a production site. No throwaway repository was created.
