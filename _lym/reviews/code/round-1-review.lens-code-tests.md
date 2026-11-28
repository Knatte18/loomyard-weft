```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or changes, I name the test that would fail if it broke.

**Behaviour → test that pins it**

1. `NeedsStoredRecord` is true for jacquard, false for tapestry, darn, motif and raddle, and refuses an unknown recipe: `TestNeedsStoredRecord` (`internal/loomrecipe/recipekeys_test.go`). Pinned.
2. The shared refusal opening from `NoStoredRecordRefusal`: pinned in full by `TestReadStoredRecordStartRefusal`'s `refusal` literal and `TestNoStoredRecordStartRefusal`'s `want` literal. Pinned.
3. The batten `StoredRecord` seam:
   - a fresh start's refusal is returned as it stands: `TestStartGuard_Refuse/StoredRecordRefusalOfAFreshStartIsReturnedAsItStands`;
   - it is skipped on a resume: `.../StoredRecordRefusalIsNotJudgedForAResume`;
   - a probe error names the probe and the re-run: `.../StoredRecordProbeErrorRefusesNamingTheProbeAndTheRerun`. Pinned.
4. Where the `StoredRecord` check sits relative to the dirty-source and leftover-parts checks: no row. The refusal row sets only `storedRecord`, so moving the check after `SourceDirty` or `PairParts` fails nothing. D5 needs only "before any worktree is made", and the integration test pins that. NIT, not filed.
5. `readStoredRecordStartRefusal`:
   - refusal of an unflagged entry, a flagged entry with no file, and an entry under a jacquard board default; passes for a stored record, tapestry, an absent slug and an unsupported recipe; the probe error: all pinned by `TestReadStoredRecordStartRefusal` rows.
   - **Gap:** no row has an unflagged entry with a record file present, D5's "stale record file" case. Dropping the `entry.Discussed` check in `entryRecordStored` fails no row.
6. Batten refuses before any write (no pull, seed, status file or worktree): `TestArmAt_JacquardEntryWithNoStoredRecordRefusesBeforeAnyWrite`. Pinned.
7. A first `loom start` refuses and writes no status file, both ways forward carry the driver and parent, and a stored record, an undiscussed tapestry entry and an existing status file pass: `TestLoomStart_JudgesAStoredRecordOnAFirstStartOnly` subtests. The full text is pinned by `TestNoStoredRecordStartRefusal`. Pinned.
8. The loom start probe failures (board open or read, wrapped at `sharedbootstrap.go:285-290`): no test. A board read can also fail on parse, which is not purely the raw-I/O failure the refusal spec exempts.
9. A first `lym loom step` of a jacquard run is refused at `bootstrapStageSeed`, reporting kind `unseeded`, which `summary.md` claims: no test. `step_test.go` pins only the stage→kind mapping, not that this refusal returns `bootstrapStageSeed`, and no test drives `step` on a jacquard seed.
10. Decision verbs:
    - `entryRecordRow` per recipe: `TestEntryRecordRow`;
    - each way forward names its row (missing record with no status file, Preflight, at Record-Seed, past Record-Seed; uncommitted record at and past Record-Seed): the new rows of `TestDecisionVerb_Refusals`;
    - darn still gets Record-Write: the existing rows;
    - the real seam wiring from the seed's recipe through `entryRecordRow`: `TestDecisionAdd_JacquardRunTakesTheRecordSeedPath`. Pinned.
11. The changed text "read the run's decision record" (decision add and replace, on a non-NotExist read error): no test asserts it, before or after. An existing gap the diff doesn't widen; not filed.
12. Record-Seed Stuck recoveries:
    - tapestry goto onto Discussion-Write, and the re-seeded jacquard run's goto plus a start that commits the tapestry seed: `TestRecordSeedStuck_RecoveriesMoveTheRunOntoDiscussion`.
    - **Gap:** the criterion's "runs Discussion on resume" / "after `lym loom start` and `lym loom resume`" has no test. Both subtests stop before the resume.

**Test economy:** no redundancy found. `TestNoStoredRecordStartRefusal` (full text) and the integration test (reached, no status file) pin different things. `TestReadStoredRecordStartRefusal` holds tier-0 cases the batten integration test doesn't. `TestEntryRecordRow` is the only tier-0 pin of the record-row mapping; the tier-0 refusal rows fake that seam.

**Findings**

- **F1.** MEDIUM, scope. `internal/loomcli/jacquardrecord_integration_test.go:598-658` (`TestRecordSeedStuck_RecoveriesMoveTheRunOntoDiscussion`). No test holds the D4 criteria that a run Stuck at Record-Seed (tapestry, and jacquard re-seeded as tapestry) "runs Discussion on resume". Both subtests stop at Discussion-Write before `lym loom resume`; the test's own doc comment says "this stops at the row the resume runs". Evidence: decision record, Acceptance criteria lines 138-139; test doc lines 593-597.
- **F2.** LOW, design. `internal/battencli/startguard_test.go`, `TestReadStoredRecordStartRefusal` (diff 001, lines 382-389). No row has an unflagged jacquard entry with a record file on the board, which D5 and `entryRecordStored` must refuse. Removing the `Discussed` check fails no row. Evidence: `startguard.go:240-249`; the table rows set `recordFile` only with `discussed=true`.
- **F3.** LOW, design. `internal/loomcli/sharedbootstrap.go:131-133` (`refuseMissingStoredRecord`, `bootstrapStageSeed`). No test pins that a first `lym loom step` of a jacquard run with no stored record is refused, or that it reports kind `unseeded`, as `_lym/landing/summary.md:36-37` claims. Only `start` is driven, in `TestLoomStart_JudgesAStoredRecordOnAFirstStartOnly`. Evidence: `step.go:15-23`; grep finds `KindUnseeded` only in `step_test.go` and `smoke_prebootstrap_integration_test.go`, neither on a jacquard seed.
- **F4.** LOW, design. `internal/loomcli/sharedbootstrap.go:284-290`. The two new board-probe failures of `loom start` ("open the board to read…", "read the entry's stored decision record") have no reaching test. A board that fails to parse is not purely a raw I/O failure, so the refusal spec's transient exemption doesn't clearly cover it. Evidence: `contracts/specs/refusal-spec.md:47`; no test in diffs 002 or 003 makes the board unreadable at `loom start`.

Tool calls:
1. One grep of tests in `loomcli`, `battencli` and `hubforge`. It checked whether any test asserts the changed decision-record read message, whether a `step` test reaches kind `unseeded`, whether a `startguard` test has a stale-file case, and whether hubforge's `AddPair` writes a board entry. My context had the diffs but not those other test files.
