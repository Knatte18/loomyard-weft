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

1. Run `go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./internal/shuttleengine -out .scratch/test-redundancy-test-cut-shuttle.md`.
   The report goes under `.scratch`, since `docs/benchmarks/test-redundancy.md` is a measurement report that stays as it is (D8).
   The tags are the overview's `## Shared Decisions` spelling of the parent's recorded command, which names the tiers so the report judges the `tier1` tests too.
   Record the stderr line `redundancy: <pkg> (<n> tests)` and the report's whole candidate table,
   the `Covering tests` column included, in the change description before step 5 overwrites the file.
2. Delete each listed candidate whose rule a kept row or flow holds:
   the rows of cards 2 to 4 or the flows of cards 5 to 8 cover it when they assert the same outcome over a case that reaches the same branch;
   otherwise the case becomes a row of the kept test.
   Delete too each test that re-checks a lower package's own answer, pins the static wording of a notice, steer text or message, or exists for one past finding that guards nothing critical.
   A test carrying `//testtiming:keep` is judged like any other, and its marker goes with it.
   A listed candidate deleted for a rule a kept row or flow holds goes only when every test its `Covering tests` column names
   stays after the cut, a row marked Removable included, since the cut also deletes tests outside the removable set;
   otherwise it stays, or its case becomes a row of a test that stays.
   Any other deletion, such as of a test the table does not list, a wording pin, a lower package's answer or a past finding,
   names in the change description the staying test or row that reaches the same branch, read in the code,
   or why it guards nothing.
3. Keep, under their names: the enforcement tests in `seam_enforcement_test.go`, `promptengine_enforcement_test.go`, `modelchoicemapping_enforcement_test.go` and `completionsignal_enforcement_test.go`, the last left unedited (D3);
   `TestCheckStart_RefusesATentThatCanReadCredentials` at `tier1`;
   `TestRunner_StartsSessionsInTenter`, `TestTentAccount`, `TestCodeRunConfinement`, `TestRevivalLine`, `TestTentReach` and `TestRunner_Brokered`, which take the tests folded into them as rows;
   and the tests `pattern/PATTERN-reed-panes.md` names as the homes of its rules, `TestRun_Interrupt_PlaysEscape`, `TestRunner_InterruptRestoring`, `TestGuardedPickerClose`, `TestGate_RepromptOverPicker`, `TestDismissPicker_Guards`, `TestRunner_Inject_RefusesAnyInterruptKey` and `TestStartup_LoadTurnAPIError`.
   Any `tier3` contract test the package holds stays too.
   A case that guards something critical, a break that lands wrong code, loses data or corrupts a record or run state, keeps a row or stays asserted by a kept row or flow.
4. Fold each rig wrapper card 1 moved that adds only scripted data into `fakeReed` and `fakeEngine` fields set by the test, and delete every helper, wrapper, export-for-test and hand-written fixture nothing reads after the cut.
   No test file outside `fakes_test.go` and `fixture_test.go` then declares a fake engine, fake reed or pane wrapper type.
   A recording under `internal/shuttleengine/testdata/` stays while a `tier0` test reads it; one whose only reader goes with no rule moving goes with it.
5. Run the report again, with the same tags and `-out`, and record its stderr line and candidate table as in step 1.
   This run lists only tests that remain and prints no covered blocks, so it cannot show lost coverage;
   it is recorded evidence only.
   Check with `grep` that every covering test named for a candidate deleted for a held rule still exists;
   where one does not, restore the candidate, or fold its case into a row of a staying test.
   The change description's root list names, for each deleted test, the row or flow now holding its rule and the kept assertion that fails on its break, or names it as a wording pin, a lower package's answer, or a past finding.
6. Update the text that names what card 1 moved or this card removed (D8): the root rows of `docs/research/no-fake-other-modules/shuttle-reed.md`, citing each kept fake at `fakes_test.go` or `fixture_test.go` and dropping each removed one, plus any comment, `pattern/*.md` background or `internal/shuttleengine/doc.go` line naming a removed test, helper, fake type or fixture.
   No background names a removed test, since step 3 keeps every test a background names, so no `pattern/*.md` edit is expected.
   The inventory's verdicts and preamble stay.

The bar: the package ends below 32701 test lines and below 277 top-level tests, counting what cards 1 to 8 add.
This card so deletes at least eight tests, to offset the seven cards 2 to 8 add, plus the lines cards 1 to 8 add.

**ImpactSummary:** Test-only across `internal/shuttleengine`'s `_test.go` files and testdata, plus wording in two docs; production code and the enforcement tests are untouched.
