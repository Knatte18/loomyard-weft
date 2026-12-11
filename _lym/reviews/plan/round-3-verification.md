---
round: 3
entries:
  - key: card3-misses-landed-runner-start-and-list
    status: closed
    finding: F1
    reason: "Card 3 (_lym/plan/03-strandbroker-client.md) now edits Handler.brokeredRuns and loomCLI.runBrokeredUngatedStart, has ProbeGated/StartGated with WriteRunStrand, takes Ended from EndedNoResult, maps GateVerdict pass/fail/empty, and its List test row builds EndedNoResult and fail-verdict runs."
  - key: card7-webster-answer-decoded-as-untagged-runresult
    status: closed
    finding: F2
    reason: "Card 7 (_lym/plan/07-webster-through-broker.md) now decodes the four snake_case keys written by runBrokeredWebster instead of websterengine.RunResult, omits fabricCommitted and warnings, names c.runAndSync (run.go:151) as the skipped call, and Uses websterCLI.runAndSync."
  - key: card8-live-driver-answered-as-joined
    status: closed
    finding: F3
    reason: "Card 8 (_lym/plan/08-loom-through-broker.md) now says a live driver strand is answered done with {joined: true, driver_guid}, tentedStart returns (proceeded, joined, driverGUID) in its Create glyph and intent, startCmd adds both keys, and the doc.go sentence names the joined answer rather than a refusal."
  - key: card8-tented-arbiter-refiles-deferred-note
    status: closed
    finding: F4
    reason: "Card 8 now lists Call.DeferredNote and Call.SettleRulings in its Edit list, says both answer no note when Deps.Brokered is set, ties the decode to ArbiterEnvelope's JSON tags, and extends the TestCall_SpawnPath brokered case to assert it."
---
