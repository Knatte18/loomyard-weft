# Card 5 — sheddriver-cut

**Custom:**
- `internal/sheddriver/config_test.go`
- `internal/sheddriver/drive_test.go`
- `internal/sheddriver/drivehandback_test.go`
- `internal/sheddriver/driverules_test.go`
- `internal/sheddriver/landingrerun_test.go`
- `internal/sheddriver/lymsettle_test.go`
- `internal/sheddriver/rig_test.go`
- `internal/sheddriver/settle_test.go`
- `internal/sheddriver/stopcount_test.go`
- `internal/sheddriver/stopidentity_test.go`
- `internal/sheddriver/stopkey_test.go`
- `internal/sheddriver/tackler_test.go`
- `internal/sheddriver/tacklerconsume_test.go`
- `internal/sheddriver/tacklerprompt_test.go`
- `internal/sheddriver/tacklerrecords_test.go`
- `_lym/landing/test-cut-figures.md`

**After:**
- `1-measure-before`
- `4-sheddriver-loop-flow`

**Intent:** Delete the narrow tests of `internal/sheddriver` that a kept row or flow covers, by the method `## Shared Decisions` names under "Deletion by the redundancy report".
The report runs as `go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./internal/sheddriver -out .scratch/test-redundancy-test-cut-shed.md`;
the package holds no `tier2` test, so `tier2` stays out of the tags, and the report file is not committed.
Every test it lists whose rule `TestDecideDrive`, `TestWakeRestarts` or the loop flow `TestGoDriver_Settle` holds is deleted, as is every test D5 deletes:
a wording pin, a lower package's own answer, a past finding no kept test needs, and a case past its rule's branch rows.
The wake cases of `TestGoDriver_WakeRestoresNoLymBound` and the halt-store cases of the stop-identity tests are judged the same way.

Kept whatever the report says: `TestToldGeometryInvariant_AllowlistOnly`, `TestListTacklerAttempts_FailedAttemptWriteListsNoAttempt` in `internal/sheddriver/tacklerrecords_linux_test.go`,
`TestDecideDrive`, `TestWakeRestarts`, `TestGoDriver_Settle` and `TestGoDriver_Wait`.

The rig's clones fold: where two rig builders build the same envelope or status, one stays and the callers of the other move to it, so no test file keeps its own copy of a rig builder.
A helper, wrapper or fixture nothing reads after the cut goes.

The run before the cut decides what goes: a test goes by the report only when that run marks it removable, since only the removable set may go together;
any other candidate is judged on its own against the kept rows and flows.
Before deleting, the card copies that run's stderr line `redundancy: <pkg> (<n> tests)` and its candidate list into its figures section, since the next run splices over the package's section of the report.
A case past its rule's branch rows, or a past finding, whose case broke before or guards a record or run state becomes a row of the table or flow that holds its rule instead of going, as D5 keeps it.
After the cut the same command runs again, and its stderr line and candidate list join the figures section as the proof that no kept test became uncovered.
Then the card runs `lym gate test --wait --no-carry --tier 1 ./internal/sheddriver` and holds the package's `tier1` git calls and processes to its before row (D6);
past either, it trims a flow or deletes a further covered test before it ends, never `lym gate baseline raise`.
Each comment in the package's files, `internal/sheddriver/doc.go` and `pattern/*.md` that names a deleted test, helper or file is updated to its replacement or drops the name (D8),
found with `grep -rn` over the repository, `.scratch`, `.lym` and `_lym` excluded, for each deleted name; this card's `doc.go` and pattern edits, if any, stay in this card.

Budget: the package ends at most 4800 test lines (5602 at the merge base) and at most 40 top-level tests other than `TestMain`.
Under `## Deleted tests` of `_lym/landing/test-cut-figures.md` the card adds an `internal/sheddriver` section:
one line per deleted test naming the row or flow now holding its rule, or naming it a wording pin, a lower package's own answer, a past finding with no kept break, or a case past its rule's branch rows.
