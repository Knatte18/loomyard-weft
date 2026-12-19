# Card 9 — root-cut

**Edit:**
- `internal/shuttleengine#`
- `docs/research/no-fake-other-modules/shuttle-reed.md`

**Uses:**
- `internal/battencli#TestWire_EverySeamFilled`
- `internal/loomcli#TestWire_BeamRecipe`
- `internal/loomcli#TestWire_DarnRecipe`
- `internal/loomcli#TestWire_EverySeamFilled`
- `internal/loomcli#TestWire_SamplerRecipe`
- `internal/testkit/envkit#TestFullEnv_FillsEverySeam`
- `internal/testkit/envkit#TestNilSeams_ReportsExactPaths`
- `internal/testkit/envkit#TestNilSeams_SkipsNilLegalPaths`

**After:**
- `1-root-rig`
- `2-root-gate-rules`
- `3-root-turn-end-rule`
- `4-root-limit-rule`
- `5-root-session-flow`
- `6-root-gated-flow`
- `7-root-usage-limit-flow`
- `8-root-startup-flow`

**Intent:**
Cut the root package's narrow tests (D6), working from the redundancy report, as the parent's recorded decision sets: one card for the package, never one card per test.

1. Run `go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./internal/shuttleengine -out .scratch/redundancy-shuttleengine-before.md`.
   The report goes under `.scratch`, since `docs/benchmarks/test-redundancy.md` is a measurement report that stays as it is (D8).
   The tags are the overview's `## Shared Decisions` spelling of the parent's recorded command, which names the tiers so the report judges the `tier1` tests too.
2. Delete each listed candidate whose rule a kept row or flow holds:
   the rows of cards 2 to 4 or the flows of cards 5 to 8 cover it when they assert the same outcome over a case that reaches the same branch;
   otherwise the case becomes a row of the kept test.
   Delete too each test that re-checks a lower package's own answer, pins the static wording of a notice, steer text or message, or exists for one past finding that guards nothing critical.
   A test carrying `//testtiming:keep` is judged like any other, and its marker goes with it.
3. Keep, under their names: the enforcement tests in `seam_enforcement_test.go`, `promptengine_enforcement_test.go`, `modelchoicemapping_enforcement_test.go` and `completionsignal_enforcement_test.go`, the last left unedited (D3);
   `TestCheckStart_RefusesATentThatCanReadCredentials` at `tier1`;
   `TestRunner_StartsSessionsInTenter`, `TestTentAccount`, `TestCodeRunConfinement`, `TestRevivalLine`, `TestTentReach` and `TestRunner_Brokered`, which take the tests folded into them as rows;
   and the tests `pattern/PATTERN-reed-panes.md` names as the homes of its rules, `TestRun_Interrupt_PlaysEscape`, `TestRunner_InterruptRestoring`, `TestGuardedPickerClose`, `TestGate_RepromptOverPicker`, `TestDismissPicker_Guards`, `TestRunner_Inject_RefusesAnyInterruptKey` and `TestStartup_LoadTurnAPIError`.
   Any `tier3` contract test the package holds stays too.
   A case that guards something critical, a break that lands wrong code, loses data or corrupts a record or run state, keeps a row or stays asserted by a kept row or flow.
4. Fold each rig wrapper card 1 moved that adds only scripted data into `fakeReed` and `fakeEngine` fields set by the test, and delete every helper, wrapper, export-for-test and hand-written fixture nothing reads after the cut.
   No test file outside `fakes_test.go` and `fixture_test.go` then declares a fake engine, fake reed or pane wrapper type.
   A recording under `internal/shuttleengine/testdata/` stays while a `tier0` test reads it; one whose only reader goes with no rule moving goes with it.
5. Run the report again, with the same tags and `-out .scratch/redundancy-shuttleengine-after.md`; it is the proof that no deleted test was the only holder of a rule.
   When it shows a block of the package that no kept test covers and a deleted test covered, restore that test's case as a row of the kept test that holds its rule, or restore the test, and run the report again until no such block is left.
   The change description's root list names, for each deleted test, the row or flow now holding its rule and the kept assertion that fails on its break, or names it as a wording pin, a lower package's answer, or a past finding.
6. Update the text that names what card 1 moved or this card removed (D8): the root rows of `docs/research/no-fake-other-modules/shuttle-reed.md`, citing each kept fake at `fakes_test.go` or `fixture_test.go` and dropping each removed one, plus any comment, `pattern/*.md` background or `internal/shuttleengine/doc.go` line naming a removed test, helper, fake type or fixture.
   No background names a removed test, since step 3 keeps every test a background names, so no `pattern/*.md` edit is expected.
   The inventory's verdicts and preamble stay.

The package ends with fewer test lines and fewer top-level tests than its base figures in the overview, counting the tests cards 1 to 8 add.

**ImpactSummary:** Test-only across `internal/shuttleengine`'s `_test.go` files and testdata, plus wording in two docs; production code and the enforcement tests are untouched.
