# Card 16 — shedengine-cut

**Custom:**
- `internal/shedengine/activity_test.go`
- `internal/shedengine/awaiting_test.go`
- `internal/shedengine/budgetexempt_test.go`
- `internal/shedengine/entry_test.go`
- `internal/shedengine/failedstop_test.go`
- `internal/shedengine/gateattempts_test.go`
- `internal/shedengine/goto_test.go`
- `internal/shedengine/gotobudget_test.go`
- `internal/shedengine/haltfacts_test.go`
- `internal/shedengine/historyfold_test.go`
- `internal/shedengine/lockedcheck_test.go`
- `internal/shedengine/progress_test.go`
- `internal/shedengine/refusal_test.go`
- `internal/shedengine/replayfinalize_integration_test.go`
- `internal/shedengine/reroute_test.go`
- `internal/shedengine/run_commitstatus_test.go`
- `internal/shedengine/run_pause_test.go`
- `internal/shedengine/run_persist_test.go`
- `internal/shedengine/run_routing_test.go`
- `internal/shedengine/status_test.go`
- `internal/shedengine/step_equivalence_test.go`
- `internal/shedengine/step_fold_test.go`
- `internal/shedengine/step_test.go`
- `internal/shedengine/takeoverrun_integration_test.go`
- `internal/shedengine/testsupport_test.go`
- `internal/shedengine/transient_test.go`
- `internal/shedengine/validate_test.go`
- `internal/shedengine/yield_test.go`
- `_lym/landing/test-cut-figures.md`

**After:**
- `1-measure-before`
- `14-shedengine-run-flow`
- `15-shedengine-hub-flows`

**Intent:** Delete the narrow tests of `internal/shedengine` that a kept row or flow covers, by the method `## Shared Decisions` names under "Deletion by the redundancy report".
The report runs as `go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./internal/shedengine -out .scratch/test-redundancy-test-cut-shed.md`;
the package holds no `tier2` test, so `tier2` stays out of the tags, and the report file is not committed.
Every test it lists whose rule `TestDecideOutcome`, `TestResumeMarks`, `TestResumeWriteDue`, `TestGotoAdmitted`, `TestRunFlow` or a kept test holds is deleted, as is every test D5 deletes:
a wording pin, a lower package's own answer such as `internal/state`'s codec or `internal/lock`'s locking, a past finding no kept test needs, and a case past its rule's branch rows.

Kept whatever the report says: `TestRun_ExternalWriteSurvivesPersist`, `TestTakeOverRun_KeepsTheStatusFileBytes`, `TestRun_CommitStatusRunsOutsideTheStateWriteLock`,
`TestRejectedRecordsPush_ReadsTheTakeover`, `TestReturnToPreviousTransition` (both named by `pattern/PATTERN-run-fsm.md`),
`TestTakeoverEntry_DeclaresShedsTakeoverKeys` with its `//lym:seam` markers, the test of `internal/shedengine/seam_enforcement_test.go`,
`TestReplayFinalizeCheck`, and the new tables and flow.
A test carrying `//testtiming:keep` is judged like any other; its marker goes with it.

The rig's clones fold: where two helpers of `internal/shedengine/testsupport_test.go` do the same work, such as the status seeds, one stays and the other's callers move to it.
A helper, wrapper or fixture nothing reads after the cut goes.

The run before the cut decides what goes: a test goes by the report only when that run marks it removable, since only the removable set may go together;
any other candidate is judged on its own against the kept rows and flows.
Before deleting, the card copies that run's stderr line `redundancy: <pkg> (<n> tests)` and its candidate list into its figures section, since the next run splices over the package's section of the report.
A case past its rule's branch rows, or a past finding, whose case broke before or guards a record or run state becomes a row of the table or flow that holds its rule instead of going, as D5 keeps it.
After the cut the same command runs again, and its stderr line and candidate list join the figures section as the proof that no kept test became uncovered.
Then the card runs `lym gate test --wait --no-carry --tier 1 ./internal/shedengine` and holds the package's `tier1` git calls and processes to its before row (D6);
past either, it trims a flow or deletes a further covered test before it ends, never `lym gate baseline raise`.
Each comment in the package's files, `internal/shedengine/doc.go` and `pattern/*.md` that names a deleted test, helper or file is updated to its replacement or drops the name (D8),
found with `grep -rn` over the repository, `.scratch`, `.lym` and `_lym` excluded, for each deleted name; `docs/benchmarks/` and `docs/research/` are left as they are.
A test name `internal/battenshed`'s run relies on, per the open risk of the decision record, is kept or its holder named in the figures section.

Budget: the package ends at most 8000 test lines (9289 at the merge base) and at most 169 top-level tests other than `TestMain`,
and its `tier1` git calls and processes end at most at its before figures.
Under `## Deleted tests` of `_lym/landing/test-cut-figures.md` the card adds an `internal/shedengine` section:
one line per deleted test naming the row or flow now holding its rule, or naming it a wording pin, a lower package's own answer, a past finding with no kept break, or a case past its rule's branch rows.
