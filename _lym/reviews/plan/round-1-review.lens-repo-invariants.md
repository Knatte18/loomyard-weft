```yaml
lens: repo-invariants
outcome: reported
```

Task: the repo-invariants lens over the plan's cards, covering test seams and tier tags, doc text the cards falsify, and card order.

**Per card, each invariant checked**

- **Card 1.** Tier: the new `receivers_helper_test.go` is untagged and holds helpers only. Held. Docs: the `loom-landing.md` rows are a target. Held. Order: first card. Held.
- **Cards 2–5.** Guards keyed on a test file are kept under their names:
  - `cmd/lym/tiersleep_test.go:21` keys on `validateprogress_test.go`;
  - `tools/codestats/scan_test.go:122` names `cli_test.go`;
  - `SANDBOX-CORE-SUITE.md:320-322` names `driverlaunch_test.go`, `driverspec_test.go` and `smoke_driverstrand_test.go`.
  Held.
- **Card 6.** Tier: both files are tier1, and the step body stays in `prreview_mail_integration_test.go`. Held. Docs: no `pattern/` or `doc.go` text names the removed tests. Held.
- **Card 7.** Tier: `TestLoomVerbsOverABadReedPair` stays tier1. Held. Docs: no text outside the package names the deleted file or tests, and the card rewrites the `resumerefusal` header. Held. Order: the new steps rely only on the fixture and the earlier steps. Held.
- **Card 8.** No seam, tier or doc impact. Held.
- **Card 9.** The `allowedLongSleepers` key file is kept. Held.
- **Card 10.** The copier fold is test-only, and `newGlyphChainRepo` still builds on `newDeltaFixtureRepo` until card 12. Order held.
- **Card 11.**
  - The new production file `gitquery.go` reads no `.Status` vocabulary, so `status_enforcement_test.go`'s allowlist is unaffected. Held.
  - `repo_test.go` is a tier0 file. Held.
  - `planglyph/doc.go:1,21` describes ownership and the error categories, both unchanged. Held.
- **Card 12.** Tier: the hostile test lands in the tier1 `delta_integration_test.go`. Held. Docs: the `webster-shed.md:75` row (`fatalTypesLoader` in `glyphchain_integration_test.go`) stays true. Held. Order: comes after cards 10 and 11. Held.
- **Card 13.** Generic. Held.
- **Cards 14 and 16.** Card 14 rewires `TestSetApproved` and `TestRewriteRefs_*`, which card 16 then deletes. That is wasted churn but not broken. Held.
- **Card 15.** `PATTERN-sole-parsers.md:72` names only the kept `TestValidate_GoldenFixture_ZeroFindings`. Held.
- **Card 16.** Docs: `loom-landing.md:228` names `failingOps` in `renumber_test.go`, but planparser's helper is `faultyIO` (`renumber_test.go:199`). This is already stale at base and the card does not cause it. Held for this card.
- **Cards 17–18.** Held.
- **Card 19.** `blockrecipes_test.go`'s helpers `withCurrentSettingNames` and `renameSettingRefs` are used only inside that file. Held.
- **Card 20.** The deleted files' helpers move to `recipe_test.go`. Held.
- **Card 21.** Tier: the three flows open with `tiergate.Require(t, 0)`, in tier0 files. Held. Order: `assertReviewBudget` and `builtProducer` are used only in `reviewbudget_test.go`, so deleting that file breaks no other file. Held.
- **Cards 22–26.** Guards: `cmd/lym/pathrules_test.go:58,61` names `TestPlanTable`, and card 25 targets it. Card 25 also edits the `loom-landing.md` rows that name the deleted loomengine files. No row names `arras_test.go` or `driver_test.go`. Held.
- **Card 27.** Docs: the `webster-shed.md:139` row is a target. Held. Order: broken, see finding 1.
- **Card 28.**
  - `burlerengine/doc.go:114` ("A done twill fixer is audited by `auditFixRound` before its gate is looked at") and `:161` stay true. Held.
  - Tier: `TestConcludeHalf`'s file is not named. See finding 2.
- **Card 29.** Order: broken by card 27's omission. See finding 1.
- **Card 30.** Every test in `template_test.go` is deleted. Its helpers stay where a row uses them. Held.
- **Card 31.** The new `export_test.go` is untagged and holds only an export-for-test var. Held. `parentreview_test.go` is tier0, and the kept tier1 `TestParentAsks_KeptCopiesAcrossProcesses` sits apart in `parentreview_integration_test.go`. Held.
- **Cards 32–33.** Held.

**Findings**

1. **MEDIUM, class consistency, cards 27 and 29.**
   - **Location:** `_lym/plan/27-burlerengine-rig.md` and `_lym/plan/29-burlerengine-engine-flow.md`.
   - **Summary:** Card 27 moves `fix_test.go`'s helpers "so the engine-flow card can delete `review_test.go` and `fix_test.go` whole", but it leaves out `fixInstructionFiles`. `engine_test.go` calls that helper, so card 29's deletion of `fix_test.go` leaves `engine_test.go` failing to build, and card 29 cannot pass its gate from the state card 27 leaves.
   - **Evidence:** `internal/burlerengine/fix_test.go:67` (`func fixInstructionFiles`) and `internal/burlerengine/engine_test.go:101` (the `fixInstructionFiles(t, root)["instruction-fix.md"]` call). Card 27's bullet lists `newFixCase` and `gateOf` but not `fixInstructionFiles`.
   - **Fix:** card 27 moves `fixInstructionFiles` into `rig_helper_test.go` with the other `fix_test.go` helpers.

2. **LOW, class consistency, card 28.**
   - **Location:** `_lym/plan/28-burlerengine-conclusion-rule.md`.
   - **Summary:** `TestConcludeHalf` is declared a tier0 table "in package `burlerengine`" but no file is named. `PATTERN-test-speed` requires each test file to name one tier, and the card does not say whether the test joins a tier0 file or opens a new `conclude_test.go` with its tier.
   - **Evidence:** Card 28's Intent paragraph on `TestConcludeHalf`, compared with card 11, which names `repo_test.go` for `TestGitQueryError`.
   - **Fix:** name the file, for example a new `conclude_test.go` whose test opens with `tiergate.Require(t, 0)`.

No throwaway repositories created.

Tool calls:
1. A grep for removed test, file and helper names across the repository, to find naming text outside the cards; the manifest held no such search.
2. A narrowed grep of `pattern/`, the six packages' non-test files and `cmd`/`tools`/inventory files, plus the tier tags of the files new tests land in; the manifest held no tier tags or doc text.
3. A grep of guard allowlists keyed on the six packages' test files and of the inventory rows naming affected files; these lie one hop outside the manifest.
4. A grep of planglyph's and burlerengine's `doc.go`, the `pattern/` text on these packages, `loom-landing.md:225-230` and planparser's `faultyIO`; these are the doc texts the rule moves could falsify.
5. A grep of planglyph's enforcement guards for file allowlists, to check whether the new `gitquery.go` trips one.
