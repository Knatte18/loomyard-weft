```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's goal points and the two added entries the entry names, and listed the goal points the diff builds differently.

**Goal points** (board entry `## Goal`, `Takes`/`Delivers`/`Exports`; the local record has no `Added after Discussion` entries, and the entry points to the source record's two F37 entries):
- G1 Takes: `stopclass.Settle` and the class constants; `hubgeom.Autonomy` converted with `stopclass.Level(level)` in `internal/loomcli/drivewiring.go`.
- G2 D3: a stop record written through `internal/state` beside the settle records, holding the open stop's key, halt-entry index and four facts.
- G3 D3: the identity is opened, closed and taken over across a restart.
- G4 D3: settle records carry the identity, class and halt-entry index.
- G5 D3: one function computes the halt count and lym's settles over the whole history, counting and excluding exactly what D3 lists; `wakeRestartGap` restores no bound.
- G6 D7: every hand-back records the four facts on its history entry, or on the stop record when the stop left none, and carries them on the notice beside `autonomy:`.
- G7 D7: every hand-back to the orch reads `settle: orch` or `settle: operator`.
- G8 Exports: the `HistoryEntry` fields, the `SettleRecord` fields, the stop record type and path helper, the halt key ("the row's producer and the stop identity joined") and the count function.
- A1/A2 (source record, added after Discussion, parent and arbiter, F37): an entry-less stop counts once through its identity, its facts go on the stop record, and its halt key holds the identity.

**Changes → goal points:**
- C1 `shedengine` `HaltFacts` embedded in `HistoryEntry`, cleared on fold (`status.go`, `run.go` `appendOrFold`): G6, G8.
- C2 `shedengine.RecordHaltFacts` (`haltfacts.go`) and its test: G6.
- C3 `shedrun.SettleRecord` fields `StopID`, `Class`, `HistoryIndex` and the `SettleOpened` action (`settle.go`): G4, G8, G3 (the opening record).
- C4 `shedrun.StopRecord`, `RecordedStop`, `HaltKey`, `StopRecordFile`/`Lock`/`Rel` (`stoprecord.go`, `paths.go`): G2, G8, A1/A2.
- C5 `sheddriver` identity lifecycle: `trackStop`, `ensureTracked`, `openFoundStop`, `closeStop`, `stamped`, and their call sites in `drive.go`: G3, G4, A1.
- C6 `sheddriver.CountAtRow` (`stopcount.go`) and `TestCountAtRow`: G5.
- C7 `recordHalt`, `haltStamp`, `driveHandBack.Stamp`, the notice suffix (`stopidentity.go`, `drivehandback.go`, `drive.go` `handBack`): G6, G7.
- C8 the `ArbiterSeam.BudgetEscalation` seam, `driveFacts.BudgetEscalation` and the loom wiring (`drive.go`, `driverules.go`, `loomcli/drivewiring.go`): forced by G4/G6, so a budget escalation carries the `budget-escalation` class.
- C9 loom deps wiring of `StopRecord`, `Autonomy` and `RecordHalt` (`loomcli/drivewiring.go`): G1.
- C10 batten deps wiring of the same (`battencli/drive.go`): forced by G6/G7, since batten runs the same driver and "every hand-back" covers it. The entry's package list omits battencli; this is not unrequested.
- C11 the stop record in the commit pathspecs (`loomcli/wiring.go`, `battencli/commitstatus.go`) and their tests: forced by G2, since the record is a durable run record.
- C12 the `stopclass` entry on the seam allowlist (`seam_enforcement_test.go`): forced by G1.
- C13 doc updates (`sheddriver/doc.go`, `shedrun/doc.go`, the `drivewiring.go` header): forced.
- C14 the driver tests in `stopidentity_test.go`: G3, G5, G6, A1.
- C15 commit 311f527, the comment rewrap: forced (comment lint).

**Goal points → changes:** G1: C9, C12. G2: C4, C5. G3: C3, C5, C14. G4: C3, C5. G5: C6. G6: C1, C2, C7. G7: C7. G8: C1, C3, C4, C6. A1/A2: C4, C5, C14.

No change is unrequested scope, and no goal point is wholly unbuilt. Three goal clauses are built differently:

**Findings**

1. MEDIUM, scope. `internal/sheddriver/stopidentity.go:512-533` (`classOf`), with `drive.go:462-480` (`handOver`).
   G5's "excluding exactly what D3 lists" is not met for a hand-over to a newer build. D3 counts nothing for "a wait: … a hand-over to a newer build", and D2's table gives that stop the class `stale-build`.
   `classOf` has no branch for `driveActionHandOver`, so a failed-state producer stop that is handed over gets `unnamed` with a nil history index. `CountAtRow` then counts it as an entry-less halt (`stopcount.go:283`, where `countsAsHalt(unnamed)` is true).
   The hand-over's notice also carries `class: unnamed` and a verdict that can read `settle: operator` at the third count.
   Evidence: `driverules.go:287-288`, the hand-over row reached for `KindProducer` through `binaryEligible`; `stopidentity.go:532`.

2. MEDIUM, scope. `internal/sheddriver/stopidentity.go:536-543` (`haltEntryIndex`).
   G6's "on its history entry, or on the stop record when the stop left none" (D7: "never on the newest entry, which belongs to an earlier verdict") is built differently for a blocked stop that appended no entry.
   `restoreUnderRunLock` persists `StateBlocked` with the history unchanged (`shedengine/run.go:624`). `haltEntryIndex` still names `len-1`, the earlier verdict's entry:
   - `RecordHaltFacts` writes the facts there when that entry is at the same row.
   - `CountAtRow` counts the stop zero times: its record has a non-nil index, so it is not entry-less, and the entry at that index is no halt entry.

3. LOW, scope. `internal/sheddriver/drive.go:1138-1148` (`handBackFailure`) and `stopidentity.go:603-608` (`ensureTracked`).
   G7 says every hand-back to the orch reads `settle: orch` or `settle: operator`. Two hand-backs carry no `settle:`:
   - When the status cannot be read, the stop is empty, `ensureTracked` returns at `key.State == ""`, `recordHalt` returns "", and the notice goes out with no stamp.
   - When `facts()` fails at an awaiting review escalation (`drive.go:366-368`), `ensureTracked` classifies with empty facts, gets the class "" (wait by design), and stamps nothing.

4. NIT, consistency. `internal/shedrun/stoprecord.go:188-190` (`HaltKey`).
   G8 and D7 define the halt key as the row's producer and the stop identity joined. `HaltKey` also joins the history length and the state.
   Readers treat the key as an opaque string, so nothing breaks; the shape differs from the one the entry fixes for consumers.

Not a finding: `CountAtRow`'s lym-settles count. The driver writes every go-rule `restep` with the class "", because `classOf` returns "" for `driveActionRestep`, so real records never add to that count. The current rule table has no lym retry row other than the waits D3 excludes; D4's retry rows are outside this entry. The function itself matches G5.

Tool calls: none.
