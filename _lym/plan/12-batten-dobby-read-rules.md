# Card 12 — batten-dobby-read-rules

**Create:**
- `plan:internal/battencli#driveFacts` -> `type driveFacts struct`
- `plan:internal/battencli#childDrives` -> `func childDrives(f driveFacts) bool`
- `plan:internal/battencli#hubSlotFacts` -> `type hubSlotFacts struct`
- `plan:internal/battencli#countsInHubSlots` -> `func countsInHubSlots(f hubSlotFacts) bool`
- `plan:internal/battencli#statusSteady` -> `func statusSteady(before, after time.Time) bool`
- `plan:internal/battencli#listingCurrent` -> `func listingCurrent(alive, ignore, found bool, listingPID, recordPID int, listingTicks, recordTicks string) bool`
- `plan:internal/battencli#runViewFlags` -> `func runViewFlags(parked, dependencyPending, paused, reachedParent bool) (noSlot, reached bool)`
- `plan:internal/battencli#TestDobbyReadRules` -> `func TestDobbyReadRules(t *testing.T)`

**Edit:**
- `internal/battencli#childDriving`
- `internal/battencli#HubSlots`
- `internal/battencli#judgeRun`
- `internal/battencli#DobbyViewReader.runs`
- `internal/battencli#dobbyRunViews`

**Uses:**
- `internal/battencli#slotPrecheckOf`
- `internal/battencli#parkedHoldsNoSlot`
- `internal/battencli#TestDobbyReading`
- `internal/battencli#TestHubSlots_CountsARunThatHoldsASlotAndLeavesOutOneThatHoldsNone`

**Intent:**
Split the dobby slot, drive and run-view rules out of their lock and mtime reads into pure functions (D1), in a new production file `internal/battencli/dobbyreadrules.go`, since `dobbyreads.go` stands at 962 lines.

- `childDrives` is the rule of `childDriving`: the run is running, the child record is found and running, the child's driver lock or run lock is held or its driver beat is live, and no pass is owed by a parent lock record, the watched marker or an LLM step.
  `driveFacts` holds those answers.
  `childDriving` keeps its read order and short cuts: it reads a later fact only when every earlier one passed, and an unread fact stays false, which gives the same answer, since the rule consults a fact only once every earlier one holds.
- `countsInHubSlots` is the per-run rule of `HubSlots`: a run `slotPrecheckOf` leaves out does not count, a done run counts only while its driver lock is held and readable, a run whose owner is unreadable or elsewhere does not count, and a run counts unless it is parked holding no slot.
  `hubSlotFacts` holds the precheck and those answers, read lazily as above; an `lymcwd.ErrInvalidAnchor` owner read still fails the whole call in `HubSlots`, before the rule.
- `statusSteady` is the repeat rule of `judgeRun`: a judgement stands when the child status's modification time did not move across it.
- `listingCurrent` is the choice of `DobbyViewReader.runs`: a live dobby's saved listing is used, unless the reader ignores it, when it is found and its pid and start ticks match the process record.
  The method calls `ReadListing` only when `alive && !r.ignoreListing`, as today (`dobbyviewreader.go:146-231`), and returns a read error there;
  otherwise it passes `found` false and zero listing fields, which the rule never consults.
- `runViewFlags` holds the inline rules of `dobbyRunViews` (`dobbyreads.go:356-520`): a parked run whose dependency is pending takes no slot, and a run reads as having reached its parent only while it is paused.
  The method reads `hubChildReachedParent` only for a paused run, as today, and passes false otherwise.

The run-row verdicts themselves (waiting, died, none, held, covered by a pause) are `runfsm.Judge`'s, in `internal/runfsm`, and `dobbyRunViews` maps the hub's files, locks and marks into its input;
that mapping is proven by the kept run rows of the dobby flow over the real modules (D1), which card 16 leaves whole.
The park rule is `dobbyengine.ParkedHoldsNoSlot`, and no test names it directly, so `parkedHoldsNoSlot` keeps its lock reads, gets no new function here, and the dobby flow keeps its parked rows and rounds (card 16).
Behaviour does not change.

`TestDobbyReadRules`, `tier0`, is one table test with one subtest per function.
Its rows carry:
the drive cases of `dobbyFlowParkedSlotRounds` (a working run drives; a run barred by a parent lock record, by the watched marker or by an LLM step does not; a dead driver with a live beat drives),
the hub slot cases of `dobbyFlowHubSlotRows` that are not the park rule (another dobby's run counts, a done run holding its driver lock counts, a done run whose lock is free does not, an owner elsewhere does not),
the steady cases (an unmoved modification time stands, a moved one judges again),
the view-reader cases of `dobbyFlowViewReader` (a live dobby's current listing, a stale one, an ignored one),
and the run-view cases (a parked run with a pending dependency takes no slot, a paused run that reached its parent reads as reached, a running one does not).
It adds about 0.1 s to one `tier0` run.

**ImpactSummary:** five readers of `internal/battencli` call new pure rules with their read order kept; no signature change, no caller outside the package.
