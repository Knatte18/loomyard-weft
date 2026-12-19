# Card 2 — loomcli-decision-verbs-fold

**Edit:**
- `internal/loomcli#`
- `docs/research/no-fake-other-modules/loom-landing.md`

**Extends:**
- `.scratch/test-cut-loom-plan-ledger.md`

**Intent:** Fold `internal/loomcli`'s `tier0` tests of the decision and card verbs into table tests (D4, D5), test files only.
The family's files are `decision_test.go`, `decisionreplace_test.go`, `ruling_test.go`, `halt_test.go`, `review_test.go`, `reviewstatus_test.go`, `circling_test.go`, `roundgate_test.go`, `parentreview_test.go`,
`arbiter_test.go`, `arbiterprompt_test.go`, `amendduringwebster_test.go`, `autorunapprove_test.go`, `gatefixer_test.go`, `fixerendguard_test.go`, `finalizeguard_test.go`, `settledguard_test.go`, `handoffvoucher_test.go`,
`renumber_test.go`, `validateparts_test.go`, `validateprogress_test.go`, `validate_test.go`, `joinparts_test.go` and `checklist_test.go`; no other file changes.

The fold, judged per verb:
- Tests that drive one verb or seam through cases of one behaviour become rows of one table test of that verb, over the receivers the rig set up.
- A test that asserts a rule a `internal/loomcore` row decides is deleted, as `PATTERN-loom-core` requires; so is one that pins a notice's or prompt's static wording (D5).
  A refusal's way forward that Go names stays asserted where its rule is tested.
- A test that exists for one past finding becomes a row only when its case broke before and no kept test catches its break.
- `validateprogress_test.go` stays a file with its tests, since `cmd/lym/tiersleep_test.go`'s `allowedLongSleepers` keys on it.
- A `//testtiming:keep` marker goes with its test; a kept case that becomes a row carries the marker's reason onto the table that holds it, or drops it when the row no longer needs one.

A `## loomcli` row of `docs/research/no-fake-other-modules/loom-landing.md` that names a helper or file this card removes or moves, such as `decisionFake`, `joinPartsDeps` or `validate_test.go`'s `indexkit.ValidateStub`, names what replaced it, its verdict kept (D8).
Every test this card removes gets its ledger line in the `loomcli` section, naming the row or table now holding its rule, or the reason it holds none.
The tables run the same calls as the tests they replace, so the card adds no time to one `tier0` run (estimate: 0 seconds).

**ImpactSummary:** Test-only change inside loomcli's decision and card verb test files; production code, other packages and the tier1 and tier2 flows are untouched.
