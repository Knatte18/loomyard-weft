---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

## Changes

- F1, `03-strandbroker-client.md`: Edit list names `Handler.brokeredRuns` and `loomCLI.runBrokeredUngatedStart`.
  The intent says `brokeredRuns` fills `BrokeredRun.Strand` and that `runBrokeredUngatedStart` uses `ProbeGated(spec, nil)` and `StartGated(spec, nil)`, writes the strand from `Run.StrandGUID`, `Run.StrandName` and `Run.RunDir` (read in `internal/shuttleengine/run.go`), then waits.
  The `List` bullet takes `Ended` from `EndedNoResult` and maps `GateVerdict` onto `*GateOutcome`; the test row builds an `EndedNoResult` run and a `fail` run.
- F2, `07-webster-through-broker.md`: the tented decode is the four snake_case keys, the envelope omits `fabricCommitted` and `warnings`, the skipped in-process run is `c.runAndSync`, and the Uses list swaps `websterengine#RunResult` for `websterCLI.runAndSync`.
  Line 36 now matches.
- F3, `08-loom-through-broker.md`: a live driver is answered as joined; `tentedStart` returns `(proceeded bool, joined bool, driverGUID string)`; `startCmd` adds `joined` and `driver_guid`; the doc.go sentence names the joined answer.
- F4, `08-loom-through-broker.md`: Edit list adds `Call.DeferredNote` and `Call.SettleRulings`; both answer no note when `Deps.Brokered` is set; the `ArbiterEnvelope` JSON tags (`internal/loomengine/arbiter.go:288-300`) were read and match; the `TestCall_SpawnPath` brokered case also asserts them.
  The shedarbiter doc.go sentence and the ImpactSummary name the new reads.

No test was added or changed, so no red-check applies.

## Self-check

- fix-consistency, LOW, card 7 line 36 still named `RunResult`: fixed.
- fix-consistency, LOW, card 8 shedarbiter doc.go sentence lacked the silenced notes: fixed.
- fix-consistency, LOW, card 8 ImpactSummary named `Settle` alone: fixed.
- fix-consistency, LOW, card 3 ImpactSummary: not a defect, per the lens itself; no change.
- fix-claims: no findings.
- fix-proposal, LOW, F5: the tented webster envelope omits `fabricCommitted` and `warnings`: deferred, since carrying them needs a wider answer from `runBrokeredWebster`, which is code outside the write surface; the card states the omission.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

- fix-proposal F5: widening the recorded webster answer so a tented envelope carries `fabricCommitted` and `warnings` needs a change to `runBrokeredWebster` (`internal/loomcli/brokerrun.go:137-142`).
  The parent decides whether to accept the narrower tented envelope the card states or to have the plan add that code change.

## Rulings

None.
