# Card 23 — shedverbs-cut

**Custom:**
- `internal/shedverbs/buildidentity_test.go`
- `internal/shedverbs/export_integration_test.go`
- `internal/shedverbs/goto_test.go`
- `internal/shedverbs/human_test.go`
- `internal/shedverbs/loop_helper_test.go`
- `internal/shedverbs/loop_integration_test.go`
- `internal/shedverbs/loop_test.go`
- `internal/shedverbs/loopwait_test.go`
- `internal/shedverbs/pause_test.go`
- `internal/shedverbs/run_test.go`
- `internal/shedverbs/status_test.go`
- `internal/shedverbs/step_test.go`
- `internal/shedverbs/steprecord_test.go`
- `internal/shedverbs/testsupport_test.go`
- `internal/shedverbs/status.go`
- `_lym/landing/test-cut-figures.md`

**After:**
- `1-measure-before`
- `20-shedverbs-verb-flow`
- `21-shedverbs-loop-flows`
- `22-shedverbs-process-tree`

**Intent:** Delete the narrow tests of `internal/shedverbs` that a kept row or flow covers, by the method `## Shared Decisions` names under "Deletion by the redundancy report".
The report runs as `go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./internal/shedverbs -out .scratch/test-redundancy-test-cut-shed.md`;
the package holds no `tier2` test, so `tier2` stays out of the tags, and the report file is not committed.
Every test it lists whose rule `TestStepRefusal`, `TestDecideChildStop`, `TestDecideExitEvidence`, `TestJudgeSnapshot`, `TestVerbsFlow`, `TestLoop_RunsUntilStopAndPrintsOneEnvelope`, `TestWaiterFlow` or a kept test holds is deleted, as is every test D5 deletes:
a wording pin, a lower package's own answer, a past finding no kept test needs, and a case past its rule's branch rows.

Kept whatever the report says: the three tests of `internal/shedverbs/seam_enforcement_test.go`;
`TestStepEnvelope_KeySetIsClosed` in `internal/shedverbs/step_test.go`, which holds the full envelope's closed key set,
and `TestStepCmd_ShortEnvelopeOnStdoutFullEnvelopeInRecord` in `internal/shedverbs/steprecord_test.go`, which holds the short ones', as `pattern/PATTERN-shed-driver.md` names those files;
the failed-write test of `internal/shedverbs/steprecord_linux_test.go`; `TestLoopIntegration_ArmingRefusalStopsAsBootstrap`; `TestLoopIntegration_ProcessTree`;
`TestLoop_RunsUntilStopAndPrintsOneEnvelope`, the loop flow; `TestLoop_RefusalsBeforeAnyStep`, which holds the step verb's refusals before any step;
and the new tables and flows, the driver-beat rows of `TestWaiterFlow` among them.
`internal/shedverbs/export_integration_test.go` keeps each export the arming test still calls and loses the rest.

The rig's clones fold: the status seeds become one, and so do the pollers `waitFor` and `waitUntil`, with their callers moved to the one that stays.
A helper, wrapper or fixture nothing reads after the cut goes.

The run before the cut decides what goes: a test goes by the report only when that run marks it removable, since only the removable set may go together;
any other candidate is judged on its own against the kept rows and flows.
Before deleting, the card copies that run's stderr line `redundancy: <pkg> (<n> tests)` and its candidate list into its figures section, since the next run splices over the package's section of the report.
A case past its rule's branch rows, or a past finding, whose case broke before or guards a record or run state becomes a row of the table or flow that holds its rule instead of going, as D5 keeps it.
After the cut the same command runs again, and its stderr line and candidate list join the figures section as the proof that no kept test became uncovered.
Then the card runs `lym gate test --wait --no-carry --tier 1 ./internal/shedverbs` and holds the package's `tier1` git calls and processes to its before row (D6);
past either, it trims a flow or deletes a further covered test before it ends, never `lym gate baseline raise`.
Each comment in the package's files, `internal/shedverbs/doc.go` and `pattern/*.md` that names a deleted test, helper or file is updated to its replacement or drops the name (D8),
found with `grep -rn` over the repository, `.scratch`, `.lym` and `_lym` excluded, for each deleted name;
the comment in `internal/shedverbs/status.go` saying `step_test.go` and `status_test.go` pin a rendering is one, when the pinning tables go.

Budget: the package ends at most 7000 test lines (8034 at the merge base) and at most 98 top-level tests other than `TestMain`,
and its `tier1` git calls and processes end at most at its before figures.
Under `## Deleted tests` of `_lym/landing/test-cut-figures.md` the card adds an `internal/shedverbs` section:
one line per deleted test naming the row or flow now holding its rule, or naming it a wording pin, a lower package's own answer, a past finding with no kept break, or a case past its rule's branch rows.
