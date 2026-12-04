```yaml
lens: code-tests
outcome: reported
```

**Lens: code-tests.** For each critical behaviour, the test that would fail if it broke:

1. **The operator's release of a parked task is refused, and the refused write leaves `board.json` unchanged.** Pinned by `TestParkGuards`, rows "the operator releases a parked task" and "the orch releases a parked task" (`internal/boardengine/park_test.go:551-561`, with the byte-compare at 605-611).
2. **Releasing a parked project's draft members is refused.** Pinned by `TestParkGuards`, row "the operator releases a parked project's members" (park_test.go:554-559).
3. **An agent session cannot park an entry, lift a park, or remove a parked entry that is not done.** Pinned by `TestParkGuards`, the orch rows (park_test.go:518-529).
4. **A merge that upserts a removed parked slug again keeps its park.** Pinned by `TestParkGuards`, row "the orch merges into a parked entry" (park_test.go:535-540). If the park were dropped, `checkParkChanges` would refuse the write or the `wantParks` check would fail.
5. **`releases` is a refactor of `stampReleases` and must judge a release the same way.** Covered by the existing queue and release-stamp tests (`queue_test.go`) and by the release rows of `TestParkGuards`.
6. **Dobby does not start a released task that stands under a park (`heldByEntry`).** Pinned at the engine level by `TestReadyToStart`, row `AParkDoesNotStart` (`internal/dobbyengine/starts_test.go:42`). The `battencli` wiring is not pinned: see finding 2.
7. **The full-autonomy triage leaves out a parked note.** Pinned at the engine level by `TestIntakeStep_UnderFull` (`intake_test.go:221-223, 248`). The `beamcli` wiring is not pinned: see finding 3.
8. **The replay merges a `parked` change made on one side.** No test pins it: see finding 1.
9. **`ListTasksBrief` fills `parked` and `parked_by`.** Pinned by `TestListTasksBrief_CarriesPark` (park_test.go:618-645).

None of the new tests is a narrow test that `TestParkGuards` or an existing test already covers. No pre-existing assertion is loosened: the dobbyengine test edits only add a row, a note and a slug.

**Findings**

1. **MEDIUM, design.** Location: `internal/boardengine/replay.go:683`.
   - Summary: no test pins the new `parked` row in `replayFields`. If the row were missing, `Same` would read a park-only change as no change. The replay would then silently drop the operator's park, and with it the release refusal and the dobby hold.
   - Evidence: `replay_test.go` asserts single fields (`beam_color` at 648, `released` at 672, `record_body_sha256` at 890), but no case covers `parked`. Nothing in the `boardengine` or `entrymerge` tests checks that the table covers every field (grep for `replayFields`, `NumField` and `reflect.` turned up none).
   - Fix: add one `parked` case to the existing table-driven replay test in `replay_test.go`. A commit that parks an entry while origin changed another field should end parked.
2. **LOW, design.** Location: `internal/battencli/dobbyreads.go:704`.
   - Summary: nothing checks that `DobbyTasks` sets `view.Parked` from `parks.Of`. If that wiring broke, dobby would start a task that was released before its park, and `TestReadyToStart` alone would not catch it.
   - Evidence: `TestDobbyTasks_ReadsDependenciesAndParent` (`internal/battencli/dobbyreading_test.go:88-133`) asserts `HeldBy` for its released task but has no `Parked` assertion.
   - Fix: give that test's released task a parked project, or a park of its own, and assert `Parked`.
3. **LOW, design.** Location: `internal/beamcli/dobbyintake.go:139`.
   - Summary: no test of `bugNotes` sets `NoteView.Parked`. A broken wiring would list parked notes in the triage line, though the board's release refusal would still block the release itself.
   - Evidence: grep for `bugNotes(` in test files found nothing.
   - Fix: none required beyond an optional assertion in whatever covers the dobby intake reading.

**Tool calls**
- Grepped the tests of `DobbyTasks`, `bugNotes` and `replayFields`: the manifest named no test files for these wirings or for the replay table.
- Listed the test functions and `HeldBy` assertions in `dobbyreading_test.go`, and the field assertions in `replay_test.go`: needed to name the test each finding would extend.
- Grepped `boardengine` and `entrymerge` tests for a test that checks the field table is complete: needed to confirm no reflection test covers the `parked` row.

I created no throwaway repositories.
