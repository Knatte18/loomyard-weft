# Card 8 — loomcli-parentpush-lower-answers

**Edit:**
- `internal/loomcli#TestParentPush_HeldLandingsSettleWithTheirDoneWrites`
- `internal/loomcli#TestAwait_AheadAwaitMergesAndSettlesOverARealHub`
- `internal/loomcli#TestLocalLanding_FlowOverOneHub`

**Extends:**
- `.scratch/test-cut-loom-plan-ledger.md`

**Intent:** Drop from `loomcli`'s parent-push flow the assertions of `internal/runpusher`'s settle rules, `settleLandings`, `settleOnOrigin` and `decideParentPush` in `parent.go`, which are runpusher's own answer (D2, D5, `PATTERN-loom-core`).

`TestParentPush_HeldLandingsSettleWithTheirDoneWrites` (`parentpush_integration_test.go`) keeps the steps that prove the seams `pusherDeps` wires: fabric's parent steps, the board's done write and the refused-push records.
- Kept: "TwoLandingsAreHeldWhileOriginIsUnreachableAndSettleOnceTheNewestLands", for the refusal record and the push with its done writes once origin answers;
  "ABeamMembersLandingIsPushedThroughTheBeamsOwnTarget", for the beam target the wiring builds;
  and "ALandingOnOriginWithItsDoneWriteFailedIsNotPushedBehindOrigin", for the board done-write seam's failure.
- Dropped: "ALandingOnOriginWhoseEntryWasPrunedIsSettledAndARecordedLandingOfASettledRunRecordsNothing" and "ALandingOfADoneRunOriginLacksIsRecordedAgain".
  Each asserts which landing the settle rules settle or record again, a choice runpusher's own tests pin.
The kept steps read no state the dropped ones left: the done-write failure step sets its own refusing board origin.
The doc comment drops the two sentences that describe the dropped steps.

The same rule holds for the two other `tier1` flows over a lower package's rows (D2, `PATTERN-loom-core`):
- `TestAwait_AheadAwaitMergesAndSettlesOverARealHub` (`aheadawait_integration_test.go`) drops each assertion of which Ahead-Await or Dependency-Await row `internal/loomshed` chooses, and keeps the assertions of the merge, the settle and the records the wiring writes;
- `TestLocalLanding_FlowOverOneHub` (`landlocally_integration_test.go`) drops each assertion of which local-landing row `internal/landingshed` chooses, and keeps the assertions of the seams' commits, pushes and records.
A step left asserting nothing of its own goes with its assertion; each flow keeps its one hub copy.

The ledger's `loomcli` section names each dropped step or assertion as `runpusher`'s, `loomshed`'s or `landingshed`'s own answer.
No flow changes its hub copies, so no builder call site changes.

**ImpactSummary:** Three loomcli tier1 flows drop their assertions of lower packages' row choices; no production code, other test or other package changes.
