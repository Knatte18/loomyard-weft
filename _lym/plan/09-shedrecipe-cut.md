# Card 9 — shedrecipe-cut

**Custom:**
- `internal/shedrecipe/config_test.go`
- `internal/shedrecipe/conformance_test.go`
- `internal/shedrecipe/entries_aheadcheck_test.go`
- `internal/shedrecipe/entries_batten_test.go`
- `internal/shedrecipe/entries_block_test.go`
- `internal/shedrecipe/entries_bouncer_test.go`
- `internal/shedrecipe/entries_burlerhalves_test.go`
- `internal/shedrecipe/entries_command_test.go`
- `internal/shedrecipe/entries_darnwrite_test.go`
- `internal/shedrecipe/entries_dependencyawait_test.go`
- `internal/shedrecipe/entries_dependencyawait_unix_test.go`
- `internal/shedrecipe/entries_describe_integration_test.go`
- `internal/shedrecipe/entries_describe_test.go`
- `internal/shedrecipe/entries_discussionwrite_test.go`
- `internal/shedrecipe/entries_drift_test.go`
- `internal/shedrecipe/entries_format_test.go`
- `internal/shedrecipe/entries_gate_test.go`
- `internal/shedrecipe/entries_gatefixer_test.go`
- `internal/shedrecipe/entries_harden_integration_test.go`
- `internal/shedrecipe/entries_harden_test.go`
- `internal/shedrecipe/entries_implementer_test.go`
- `internal/shedrecipe/entries_multillm_test.go`
- `internal/shedrecipe/entries_parts_test.go`
- `internal/shedrecipe/entries_planwrite_test.go`
- `internal/shedrecipe/entries_prreview_test.go`
- `internal/shedrecipe/entries_raddle_test.go`
- `internal/shedrecipe/entries_recordseed_test.go`
- `internal/shedrecipe/entries_recordwrite_test.go`
- `internal/shedrecipe/entries_samplersession_test.go`
- `internal/shedrecipe/entries_simple_test.go`
- `internal/shedrecipe/entries_weaver_test.go`
- `internal/shedrecipe/env_test.go`
- `internal/shedrecipe/fixture_test.go`
- `internal/shedrecipe/multillm_fixture_test.go`
- `internal/shedrecipe/paths_test.go`
- `internal/shedrecipe/registry_test.go`
- `_lym/landing/test-cut-figures.md`

**After:**
- `1-measure-before`
- `7-shedrecipe-construction-table`
- `8-shedrecipe-gate-table`

**Intent:** Delete the narrow tests of `internal/shedrecipe` that a kept table or flow covers, by the method `## Shared Decisions` names under "Deletion by the redundancy report".
The report runs as `go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./internal/shedrecipe -out .scratch/test-redundancy-test-cut-shed.md`;
the package holds no `tier2` test, so `tier2` stays out of the tags, and the report file is not committed.
Every test it lists whose rule `TestEveryEntry_Construction`, `TestResolveGateSpec` or a kept behaviour test holds is deleted, as is every test D5 deletes:
a construction test the construction table now covers, a wording pin, a lower package's own answer such as `TestFinalizeEntry_LandingRejected`, a past finding no kept test needs, and a case past its rule's branch rows.
A test that mixes conformance rows with behaviour loses its conformance rows and keeps the rest.

Kept whatever the report says: `TestCoverageGuard` in `internal/shedrecipe/coverage_guard_test.go`, `TestToldGeometryInvariant_AllowlistOnly` in `internal/shedrecipe/seam_enforcement_test.go`,
`TestEveryEntry_Construction`, `TestResolveGateSpec`, and `TestMultiLLMFixtureRecipe_BuildsAndRunsAgainstFakeSeats` with its `testdata/multillm-recipe.yaml`.
`internal/shedrecipe/registry_test.go` keeps its path, which `tools/tapestryrename/tables.go` names as a rename-table key.
Both `tier1` tests stay: the clean gate of `TestDescribeEntry_CleanGateAsksToUndoAStrayEdit` lints a real git worktree, and the verify gate of `TestHardenFixEntry_VerifyAsksTheHardenKey` lints the overview over a git repository, so neither case runs without git.

The rig's clones fold: where two helpers of `internal/shedrecipe/fixture_test.go` do the same work, such as `writeStencil` and `writeStencilFile`, one stays and the other's callers move to it.
A helper, wrapper or fixture nothing reads after the cut goes.

The run before the cut decides what goes: a test goes by the report only when that run marks it removable, since only the removable set may go together;
any other candidate is judged on its own against the kept rows and flows.
Before deleting, the card copies that run's stderr line `redundancy: <pkg> (<n> tests)` and its candidate list into its figures section, since the next run splices over the package's section of the report.
A case past its rule's branch rows, or a past finding, whose case broke before or guards a record or run state becomes a row of the table or flow that holds its rule instead of going, as D5 keeps it.
After the cut the same command runs again, and its stderr line and candidate list join the figures section as the proof that no kept test became uncovered.
Then the card runs `lym gate test --wait --no-carry --tier 1 ./internal/shedrecipe` and holds the package's `tier1` git calls and processes to its before row (D6);
past either, it trims a flow or deletes a further covered test before it ends, never `lym gate baseline raise`.
Each comment in the package's files, `internal/shedrecipe/doc.go` and `pattern/*.md` that names a deleted test, helper or file is updated to its replacement or drops the name (D8),
found with `grep -rn` over the repository, `.scratch`, `.lym` and `_lym` excluded, for each deleted name.
`docs/benchmarks/test-redundancy.md` and `docs/research/` are left as they are.

Budget: the package ends at most 8500 test lines (9696 at the merge base) and at most 120 top-level tests other than `TestMain`.
Under `## Deleted tests` of `_lym/landing/test-cut-figures.md` the card adds an `internal/shedrecipe` section:
one line per deleted test naming the row or flow now holding its rule, or naming it a wording pin, a lower package's own answer, a past finding with no kept break, or a case past its rule's branch rows.
