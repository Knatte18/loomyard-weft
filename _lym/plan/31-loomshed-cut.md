# Card 31 — loomshed-cut

**Custom:**
- `internal/loomshed/aheadcheck_test.go`
- `internal/loomshed/aheadscope_test.go`
- `internal/loomshed/amendment_test.go`
- `internal/loomshed/cancellation_test.go`
- `internal/loomshed/citations_integration_test.go`
- `internal/loomshed/cleangate_integration_test.go`
- `internal/loomshed/ctx_test.go`
- `internal/loomshed/darnwrite_test.go`
- `internal/loomshed/dependencyawait_test.go`
- `internal/loomshed/discussionwrite_test.go`
- `internal/loomshed/fixture_test.go`
- `internal/loomshed/formatstep_test.go`
- `internal/loomshed/gatefindings_test.go`
- `internal/loomshed/gates_test.go`
- `internal/loomshed/generation_test.go`
- `internal/loomshed/guardpass_test.go`
- `internal/loomshed/interruptpolicy_test.go`
- `internal/loomshed/partcheck_test.go`
- `internal/loomshed/partsrotate_test.go`
- `internal/loomshed/patternbase_integration_test.go`
- `internal/loomshed/planwrite_test.go`
- `internal/loomshed/prrework_test.go`
- `internal/loomshed/publishfailure_test.go`
- `internal/loomshed/raddlecheck_test.go`
- `internal/loomshed/raddlefile_test.go`
- `internal/loomshed/raddlestate_test.go`
- `internal/loomshed/raddlewrite_test.go`
- `internal/loomshed/recordseed_test.go`
- `internal/loomshed/recordwrite_test.go`
- `internal/loomshed/redfirstgate_test.go`
- `internal/loomshed/samplersession_test.go`
- `internal/loomshed/seed_test.go`
- `internal/loomshed/stub_test.go`
- `internal/loomshed/verifybudget_test.go`
- `internal/loomshed/verifygate_budget_integration_test.go`
- `internal/loomshed/verifygate_crash_integration_test.go`
- `internal/loomshed/verifygate_integration_test.go`
- `internal/loomshed/verifygate_rerun_integration_test.go`
- `internal/loomshed/verifygate_test.go`
- `internal/loomshed/weaver_test.go`
- `internal/loomshed/webster_test.go`
- `_lym/landing/test-cut-figures.md`

**After:**
- `1-measure-before`
- `26-loomshed-rework-rule`
- `27-loomshed-implementer-rule`
- `29-loomshed-write-flows`
- `30-loomshed-gate-flows`

**Intent:** Delete the narrow tests of `internal/loomshed` that a kept row or flow covers, by the method `## Shared Decisions` names under "Deletion by the redundancy report".
The report runs as `go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./internal/loomshed -out .scratch/test-redundancy-test-cut-shed.md`;
the package holds no `tier2` test, so `tier2` stays out of the tags, and the report file is not committed.
Every test it lists whose rule `TestDecideAwait`, `TestLiveRound`, `TestImplementerBlocks`, `TestDecideRedFirstExempt`, `TestDecideRedFirstRun`, a write, await, raddle or gate flow, or a kept test holds is deleted,
as is every test D5 deletes: a wording pin, a lower package's own answer such as the plan, parts and raddle parsers' findings, a past finding no kept test needs, and a case past its rule's branch rows.
A plan gate test that re-checks a parser's findings keeps only the shed decision over them.

Kept whatever the report says: `TestToldGeometryInvariant_AllowlistOnly` in `internal/loomshed/seam_enforcement_test.go`;
`TestPlanGateFindings`, the kept plan gate flow through `planglyph.NewSlottedIndex`, so `cmd/lym/treesitterlink_integration_test.go` keeps `internal/loomshed` on its allowed links;
`TestVerifyGate_Flow`, `TestCleanGate`, `TestRedFirstGate_GitCases`; and the new tables and flows.
A test carrying `//testtiming:keep` is judged like any other; its marker goes with it.

The rig's clones fold: where two helpers of `internal/loomshed/fixture_test.go` do the same work, such as `writeTestFile` and `writeCitationFiles`, one stays and the other's callers move to it;
a git test left building its repo inline takes `newScratchRepo`.
A helper, wrapper or fixture nothing reads after the cut goes.

The run before the cut decides what goes: a test goes by the report only when that run marks it removable, since only the removable set may go together;
any other candidate is judged on its own against the kept rows and flows.
Before deleting, the card copies that run's stderr line `redundancy: <pkg> (<n> tests)` and its candidate list into its figures section, since the next run splices over the package's section of the report.
A case past its rule's branch rows, or a past finding, whose case broke before or guards a record or run state becomes a row of the table or flow that holds its rule instead of going, as D5 keeps it.
After the cut the same command runs again, and its stderr line and candidate list join the figures section as the proof that no kept test became uncovered.
Then the card runs `lym gate test --wait --no-carry --tier 1 ./internal/loomshed` and holds the package's `tier1` git calls and processes to its before row (D6);
past either, it trims a flow or deletes a further covered test before it ends, never `lym gate baseline raise`.
Each comment in the package's files, `internal/loomshed/doc.go` and `pattern/*.md` that names a deleted test, helper or file is updated to its replacement or drops the name (D8),
found with `grep -rn` over the repository, `.scratch`, `.lym` and `_lym` excluded, for each deleted name.

Budget: the package ends at most 10500 test lines (12046 at the merge base) and at most 97 top-level tests other than `TestMain`,
and its `tier1` git calls and processes end at most at its before figures.
Under `## Deleted tests` of `_lym/landing/test-cut-figures.md` the card adds an `internal/loomshed` section:
one line per deleted test naming the row or flow now holding its rule, or naming it a wording pin, a lower package's own answer, a past finding with no kept break, or a case past its rule's branch rows.
