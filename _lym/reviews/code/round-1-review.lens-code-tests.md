```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: checking that each critical behaviour of the diff has a test that would fail if it broke, and that the new tests stay economical.

**Critical behaviour → the test that pins it**

1. Each listed report opens with a valid preamble, and the index outcome agrees with its status.
   - Pinned by `TestResearchPreamble_ListedReportsOpenWithThePreamble` over the real tree, with a floor of 100 entries (`cmd/lym/researchpreamble_test.go:244-255`).
   - The checker's own refusals are pinned by the table `TestResearchPreamble_FailuresNameTheBreak` (`:257-324`).
2. The `research` profile carries an `opus[medium]` writer and `report_dir: docs/research`; the `docs` profile has no `report_dir`.
   - Pinned by `TestTemplateDarnOnlyProfiles`, which compares each darn block's whole settings map with `DeepEqual` (`internal/runprofile/runprofile_test.go:231-272`).
3. The profile name lists hold `research`.
   - Pinned by `TestLoad`'s first row (`runprofile_test.go:46-47`).
   - Also pinned by `stepProfiles` and both unknown-profile refusals in `internal/boardcli/verbs_test.go:1197,1244,1283`.
4. The bench-pair guard admits a darn writer on a `research` run and refuses one on another profile.
   - Pinned by `TestSandboxedRoleGuard`'s bench rows: `AddFromTaskWorktree` on research, `RunOnAnotherProfile` on light (`internal/fabriccli/roleguard_test.go:464-477`).
   - A guard still keyed on `DocsProfile` would fail the research rows.
5. The retro task is filed on the `research` profile.
   - Pinned by `TestPlan_TaskFieldsFilesOneDarnTaskOnTheResearchProfileWithAnOpusWriter` against a literal `"research"` (`internal/retroengine/retro_test.go:188-202`).
6. The report passage fills `report_index`, a value Go fills.
   - Pinned by `TestDarnSpec`'s report row (`reportIndex` in `wantAfterStep4`, `internal/darnengine/spec_test.go:99,140`).
7. A hub holding the earlier `docs` block follows the template on reconcile: `report_dir` drops and `research` is gained.
   - Pinned by the existing broad follow test in `internal/configsync/configsync_test.go`, through the row "the untouched file takes the new template" (around `:884-930`).
   - That row compares against the whole current template. The diff adds no row for this, and needs none.

No removed or widened assertion was found. The runprofile docs test moved into a two-row table with the same checks (settings map and tapestry refusal), and `docs` lost `report_dir` only because the template asks for that.

**Findings**

1. **BLOCKING (consistency):** a test pins a stencil's static prose.
   - Location: `internal/darnengine/spec_test.go:140`, where `wantAfterStep4: []string{reportPath, reportIndex, "`status: open`"}`.
   - `` "`status: open`" `` is static prose of `contracts/stencils/darn/darn-fragment-report.md:16`, not a value Go fills.
   - It breaks `PATTERN-test-speed`: "No test pins a stencil's static prose … a value Go fills, reads or names … Review guards the wording" (`pattern/PATTERN-test-speed.md:332-336`). A listed constraint's violation is BLOCKING under the round's rules.
   - Fix: drop the `` "`status: open`" `` element and keep `reportPath` and `reportIndex`, which Go fills.
2. **LOW (design):** `TestResearchPreamble_FailuresNameTheBreak` gives every refusal of a non-critical doc check its own row (14 rows, `cmd/lym/researchpreamble_test.go:265-302`).
   - `PATTERN-test-speed` allows a row only for a case that broke before or guards something critical (`pattern/PATTERN-test-speed.md:317-319`). No refusal here can land wrong code or corrupt a record.
   - The `ExtraField` row also pins `yaml.v3`'s error text, including the Go type name `main.researchPreamble` (`:282-283`). A library upgrade or a type rename breaks it with no behaviour change.
   - Fix: fold it into a few rows. For example, one passing report per status shape, and one report carrying several breaks at once, asserting the joined failures. Assert the extra-field failure by its own prefix, not by yaml's message.

I made no tool calls and created no throwaway repository.
