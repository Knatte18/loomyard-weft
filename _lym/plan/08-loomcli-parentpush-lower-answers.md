# Card 8 — loomcli-parentpush-lower-answers

**Edit:**
- `internal/loomcli#TestParentPush_HeldLandingsSettleWithTheirDoneWrites`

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

The ledger's `loomcli` section names each dropped step as `runpusher`'s own answer.
The flow keeps its hub copies, so no builder call site changes.

**ImpactSummary:** One loomcli tier1 flow drops two steps that assert runpusher's settle rules; no production code, other test or other package changes.
