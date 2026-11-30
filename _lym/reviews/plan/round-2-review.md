---
verdict: BLOCKING
findings:
  - id: F16
    severity: BLOCKING
    class: scope
    location: _lym/plan/06-replay-classification.md:121
    summary: "Card 6 restores the starting tip only after a failed action, but today `replayBolt` also restores it when a read after the pick fails (the tip after the picks, the changed files, the end tip). In the flow those are phase reads, and `runRule` returns a failed local read at once, so a Bolt replay would be left on upstream with its local commits missing or half applied (D5)."
    fix: "In card 6's steps 5 and 6: (1) ask `FieldReplayBaseline` after the pick for every `StoreBolt` replay, with or without a by-entry step, as `replayBolt` reads it today (replay.go:807-814); (2) state that the reader keeps a failed `FieldReplayBaseline` or `FieldReplayEnd` read in `ReplayFacts` and returns nil, so `runRule` does not end the flow, and that the rule then lists `ActionReplayRestore` with the start tip; (3) keep `KindCommitsDropped` recorded before the end read, as today (replay.go:827-833), so a failed end read still records it; (4) drop the `FieldReplayEnd` ask for `StoreRecords`, since `replayWeft` reads nothing after `cherryPickOnto` (replay.go:499-509) and a failed added read would fail a replay that landed; (5) add `TestReplayFlow` rows: a failed baseline read and a failed end read each list the restore. No target changes."
  - id: F17
    severity: BLOCKING
    class: consistency
    location: _lym/plan/07-pull-verdicts.md:86
    summary: "Card 7's step 3 reads the move record and the empty own marker, then asks `FieldWeftFetch`, and only after that says a stop ends the flow. Today `weftAnchorStopBeforePull` returns on either stop before any fetch (pull.go:135-145), so the plan's order adds a fetch to a path that refuses early (D2, D5)."
    fix: "In card 7's step 3, state that a standing move record, and failing that an empty own marker, asks `FieldWeftBranch` and ends the flow with the anchor stop with no `FieldWeftFetch`; that the marker is not read past a standing move record, as today; and that only with neither stop does the rule ask `FieldWeftFetch`, whose upstream anchor stop then does the same. Add the `TestPullFlow` row: a move-record stop and an empty-marker stop each ask the branch and never the fetch. No target changes."
  - id: F18
    severity: BLOCKING
    class: consistency
    location: _lym/plan/11-reconcile-verdicts.md:99
    summary: "Card 11 reads the on-disk junction names in `FieldSweepJunctions` before the wire. Today `applyStaleRemoval` scans after `wireJunctionSet` and `wireScratchLink` (reconcile.go:261-286, 625-636). For a pair whose anchored directory is missing until wiring creates it, the early scan fails and adds a `stale-removal skipped` note today's reconcile never prints (D2, D3, D5)."
    fix: "In card 11's step 6, make the first `FieldSweepJunctions` read hold `checkJunctionHealth`'s answer and the wired names alone. After `ActionJunctionWire` (when listed) and `ActionScratchLink` have run, whatever their outcome, have the rule ask `FieldSweepJunctions` a second time for the desired names and the on-disk names with the scratch link left out, and list `ActionJunctionRemove` from that read; the skip note comes from that second read. Add the `TestReconcileSweepFlow` row that pins the on-disk read after the wire and the scratch link. The order matters because `scanOnDiskJunctionNames` lists the anchored directory (reconcile.go:547-551), which `fslink.CreateDirLink` creates as the link's parent. No target changes."
prior:
  - id: F1
    status: resolved
    answer: "Settled by the added entry 'Plan keeps D2 and D3 rule shape for every verb'; the overview and cards 5 to 9 and 11 now carry option (b)."
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
  - id: F15
    status: resolved
---

All prior findings are resolved.
Three of the flows recast under the parent's ruling order or cover today's reads wrongly.
I judged them by reading the cards against the engine code; I ran no build or test.

### [BLOCKING] A failed read after the pick no longer restores the Bolt tip

**Location:** `_lym/plan/06-replay-classification.md:121`

**Issue:** `replayBolt` wraps every failure past `cherryPickOnto` in `restoreOnFailure`, the three reads included (`internal/fabricengine/replay.go:798-833`).
Card 6 makes those reads phase fields and lists `ActionReplayRestore` only for a failed action.
`runRule` returns a read error that is no transport failure as soon as it occurs (`internal/fabricengine/executor.go:138-141`), so the rule is never asked to restore.
The card also asks the baseline only when there is a by-entry step, while its verdict compares the end tip with "the tip after the picks" for every Bolt replay.

### [BLOCKING] The pull's early weft stops now come after a fetch

**Location:** `_lym/plan/07-pull-verdicts.md:86`

**Issue:** A move record or an empty own marker stops today's pull before `f.records.Fetch()` runs (`internal/fabricengine/pull.go:135-145`).
Step 3 orders the fetch between reading those two stops and acting on them.
No `TestPullFlow` row the card names would catch the added fetch.

### [BLOCKING] The reconcile sweep scans junctions before it wires them

**Location:** `_lym/plan/11-reconcile-verdicts.md:99`

**Issue:** The stale-removal read is a mid-flow re-read made after the repair (`internal/fabricengine/reconcile.go:282-286`, `624-636`), which D3 requires to stay a boundary.
Card 11 folds it into the field read before the wire.
`internal/fabricengine/reconcile.go:442` records that wiring creates directories on its way past.

## Rejected

- Card 7 places the `InstallReplay` call at `pull_integration_test.go:327` in `TestPull_WeftDivergedAndWarpFetchFails_PartialError`; it sits in the helper `newDivergedWeftFixture`. The card removes every call and the import either way, and no commit in those tests touches a run directory, so no run ledger is needed.
- Card 9's `ParentTipFacts` names no field for the caller's `fetch` flag, which the rule's phase choice needs; an implementer has to add it, and nothing else follows from the omission.
- Card 11 asks `FieldSweepMarker` a second time after the marker commit. The committed-marker read is in-process, so it starts no git process today's sweep does not.
- Card 8 deletes the `fetch failure skips with nothing written` subtest. `cmd/lym/stencilseed_integration_test.go` still drives a failed fetch to the `fetch_failed` skip through a real Bolt.
- `endEntryOnOrigin` in `pushclasses_integration_test.go` has no caller in the package, yet cards 6 and 8 keep board helpers for it. The package still compiles, and the file belongs to an earlier part's concern.
