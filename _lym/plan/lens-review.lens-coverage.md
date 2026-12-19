```yaml
lens: coverage
outcome: reported
```

Coverage lens: does every decision and criterion have a card and a test that reaches it?

**Findings**

1. **BLOCKING — D4 planglyph, card 12, hostile-git test.**
   - Card 12 says `TestHostileGit_RunsNoPlantedCodeAndIsNoQuarryOutage` calls `t.Parallel()` "since the stand-in shapes set PATH only for the exec they start". That premise is false.
   - Evidence: `internal/planglyph/delta_integration_test.go:75` says "It is serial: it replaces PATH", and `:126` calls `t.Setenv("PATH", bin)`. `t.Setenv` panics in a test that called `t.Parallel()`.
   - The planned test cannot pass as written, so D4's "one hostile-git test" criterion goes unmet. The test must stay serial, or put each stand-in shape in a serial subtest.

2. **MEDIUM — D5 and D6 review criteria, the test-cut ledger Shared Decision.**
   - Cards 1 and 32 put the before and after figures and the per-test list in `.scratch/test-cut-loom-plan-ledger.md`, a file that is never committed. The plan says "the landing's change description reads" it.
   - Evidence: `_bolt/_lym/stencils/landing/landing-template-describe.md` mentions no scratch file and no ledger (a grep for scratch, ledger, figures and "before and after" finds nothing).
   - No card makes the change description carry D5's per-package list or D6's per-package figures, so those criteria have no carrier past `.scratch`.

3. **MEDIUM — Goal ("each package keeps every rule tested") and D4 planparser, card 15.**
   - Card 15 deletes the single-check tests and gives no row to a list of checks, saying "a card-shape rule the golden plan's parse already reaches … get[s] no row". The dropped checks are:
     - `card-type-missing`, `card-custom-not-alone`, `card-retired-label`
     - `rename-format`, `rename-mechanic-missing`, `rename-to-not-handle`, `rename-from-not-glyph`, `rename-namespace-pair`
     - `card-field-empty`, `card-field-overlap`, `impact-summary-multiline`, `prosa-symbol-target`
     - `resign-not-member`, `after-card-unknown`, `card-path-malformed`
     - `format-unrecognized` and `plan-unapproved`, which are named only as an example
   - `TestValidate_GoldenFixture_ZeroFindings` reaches a check only on its silent side. A check broken so that it never fires still gives zero findings, so these rules are left untested.
   - The card also claims, with no evidence, that the glyph-shape and verify-line rows are "past finding[s] whose break no kept test catches".

4. **MEDIUM — D2 loomcli candidates (Ahead-Await and local landing), and D5.**
   - D2 says the Ahead-Await row choices are `internal/loomshed`'s and the local-landing choices are `internal/landingshed`'s. `PATTERN-loom-core` deletes a `loomcli` test of a rule a landing engine owns.
   - Cards 4 and 5 cut only the tier0 assertions of those choices.
   - The tier1 flows `aheadawait_integration_test.go` (`TestAwait_AheadAwaitMergesAndSettlesOverARealHub`) and `landlocally_integration_test.go` have no card dropping their assertions of those lower-package rows.
   - Card 9's redundancy report judges whole tests, not assertions inside a kept flow, so it cannot carry that drop either.

5. **MEDIUM — guards a PATTERN background names, cards 13 and 17.**
   - Card 13's kept list leaves out `alphabetscan_enforcement_test.go`. That file is the tier0 scan `pattern/PATTERN-language-table.md:66-71` names as the alphabet rule's enforcement.
   - Card 17 keeps only `TestRefKindEnumMatchesAllRefKinds`, `TestLedgerCompleteness` and the `shape_enforcement_test.go` guards. It does not keep `TestRefGateConstantsMatchLedger`, the "refGate constants to ledger keys sync meta-test" that `pattern/PATTERN-sole-parsers.md:82-84` lists as an enforcing check.
   - A report-driven deletion can remove a guard that covers no production lines, which leaves a PATTERN rule with no enforcing test.

6. **MEDIUM — D4 `builderCallCap` timing, card 9.**
   - D4 counts the builder call sites "after the run's last merge of its parent branch". Card 9 runs at position 9 of 32, and parent merges can land after it, up to landing.
   - A later landing that removes sites leaves the cap above the count, so "the cap test fails on one more" no longer holds. One that adds sites fails the cap test outside any card.
   - No card recounts at the last merge.

7. **MEDIUM — D4 git-call criterion and D1, card 32.**
   - Card 32's targets are `internal/burlerengine#` and the ledger. Its fix rule for a risen figure is "folding the risen package's remaining steps", which would edit `loomcli` or `planglyph` outside its targets.
   - It is also a rule to act on a fact discovered while the card runs (the rubric's research-step bullet). So the D1 and D4 figure criteria have no card that can actually make the fix.

8. **MEDIUM — D3 review criterion ("no two test files declare helpers doing the same job").**
   - In planglyph, card 10 folds only the fixture copiers. `writePlanFixture` (`planfixture_helper_test.go:21-57`) still duplicates `writeLanguagePlan` (`glyphchain_helper_test.go:320-347`), and `writeFixtureFiles` still duplicates `applyEdits`.
   - In planparser, card 14 folds only `richOverview` and `rewriteOverview`. Three plan-file writers stay in different files: `writePlanFiles` (parse_test.go), `writePart` (join_test.go:33) and the new `goodPlanVariant`.
   - In loomengine, card 23 leaves the four config-literal builders that cards 23 and 25 do not fold: `discussionTableConfig`, `planTableConfig`, `partsTableConfig` and `partsPlanConfig`.

9. **LOW — D4 loomrecipe criterion ("each flow asserts a route the recipe's own rows or settings decide"), card 21.**
   - Card 21's `TestResumeFlow` keeps four rows. "a resumed run re-calls Weave instead of restarting at Preflight" and "a crash resume recalls its row" are named by D4, but the exploration classed them as `shedengine`'s own resume mechanics.
   - "Discussion-Write respawns rather than reporting done off a file's existence" and "live matching run attached" are producer and attach behaviour.
   - The card shows no recipe row or setting that decides those two, so their rows break the criterion and D5.

10. **LOW — D8, cards 2–5 and 9.**
    - These cards may remove or move the `loomcli` helpers that rows of `docs/research/no-fake-other-modules/loom-landing.md` name: `raddleVerbDeps`, `joinPartsDeps`, `probingHalfRunner`, `indexkit.ValidateStub`, and the `parity_test.go` and `validate_test.go` rows.
    - Only card 1 lists `loom-landing.md` as a target, so a D8 edit made in those cards falls outside their targets.

11. **LOW — D4 burlerengine, card 28.**
    - Card 28 has no row for the nil fork audit under a fix fan. In that case `auditFixRound` returns the "spawned 0 fork(s)" warning with the audit marked as ran (`internal/burlerengine/cluster.go:940-942`). A conclusion that skipped the audit on a nil audit would pass every planned row.

12. **LOW — the added entry's redundancy command, card 9.**
    - Card 9's `-tags tier0,tier1,tier2` runs `loomcli`'s tmux-tier tests through a raw `go run`. The session rules refuse tmux-tier go runs, and `verify-module-wide` flags a `-tags` holding `tier2`.
    - The card names no way forward if the guard refuses the command. This follows the parent's decision, so it is flagged as a risk only.

**Calls made**
- One Bash call read `delta_integration_test.go`'s PATH and Parallel lines, `landing-template-describe.md` for a ledger reference, and the `PATTERN-language-table.md` and `PATTERN-sole-parsers.md` enforcement lines. My context lacked the hostile test's serial setup, the describe stencil's inputs and the guard lists those backgrounds name.
