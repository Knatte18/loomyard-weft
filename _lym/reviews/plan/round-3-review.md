---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: scope
    location: _lym/plan/03-strandbroker-client.md:20
    summary: "Card 3 does not carry the amendment 'Card 3 writes the run strand where the landed runner starts and lists runs': it still edits loomCLI.runBrokered and Handler.facts, probes and starts through Attach and Run, and maps Ended and the gate verdict without the landed fields."
    fix: "Edit card 3 in four places. (1) Edit list: replace `internal/loomcli#loomCLI.runBrokered` with `internal/loomcli#loomCLI.runBrokeredUngatedStart`, and `internal/strandbroker#Handler.facts` with `internal/strandbroker#Handler.brokeredRuns`; the combined lym loom validate-plan --overlay run over these two swaps plus the fixes of F2 to F4 reported no blocking finding the baseline lacks. (2) Intent paragraph at lines 63 to 65: say `Handler.brokeredRuns` fills `BrokeredRun.Strand` from `ReadRunStrand` beside the request and result it reads per run, since `Handler.facts` reads its runs only through `brokeredRuns`; and say `runBrokeredUngatedStart` probes with `ProbeGated(spec, nil)` in place of `Attach` and starts with `StartGated(spec, nil)` in place of `Run` when no live run matches, both of which hand back a `*Run` (attach.go:66, run.go:575), writes the strand of the handle it holds with `WriteRunStrand` either way, then waits the handle and records the result as it does now. (3) The `List` bullet at lines 58 and 59: `Ended` is taken from the listing's `EndedNoResult` (strandbroker/facts.go:104), not recomputed from `RunnerLive`, and the result's `GateVerdict` string (rundir.go:51) maps onto shuttle's `*GateOutcome`: `pass` to `Passed` true, `fail` to `Passed` false, empty to nil. (4) The test bullet at line 80: the `List` row builds its ended run with `EndedNoResult` set and its finished run with a `fail` verdict. Unverified: which accessor on `*Run` answers the strand's GUID and full name for `WriteRunStrand`; I did not read it, so the fixer reads `internal/shuttleengine/run.go` for it."
  - id: F2
    severity: BLOCKING
    class: scope
    location: _lym/plan/07-webster-through-broker.md:38
    summary: "Card 7 does not carry the amendment 'Card 7 decodes the webster answer's snake_case keys': it decodes the answer as websterengine.RunResult, which has no JSON tags, and writes the envelope RunE writes today, fabricCommitted and warnings included."
    fix: "Edit card 7 in three places. (1) Intent line 38: the tented branch decodes the kind's answer as its four keys `outcome`, `stuck_reason`, `batches_done` and `summary_title` (written by runBrokeredWebster, loomcli/brokerrun.go:137-142), not as `websterengine.RunResult`, and writes those four in its envelope; the tented envelope leaves out `fabricCommitted` and `warnings`, which the recorded answer does not carry (the in-process envelope at run.go:157-164 holds both). (2) Intent line 35: the in-process run the branch skips is the call of `c.runAndSync` (run.go:151), and the branch sits ahead of it. (3) Uses list: replace `internal/websterengine#RunResult` with `internal/webstercli#websterCLI.runAndSync`; the combined overlay run over this swap reported no blocking finding the baseline lacks."
  - id: F3
    severity: BLOCKING
    class: scope
    location: _lym/plan/08-loom-through-broker.md:71
    summary: "Card 8 does not carry the amendment 'Card 8's tented start answers a live driver as joined': it says the host runner refuses a live driver as a join, but the landed runBrokeredLoomDriver answers it done with joined true and the driver GUID, and tentedStart answers only a bool."
    fix: "Edit card 8 in four places. (1) Line 71: replace 'refuses a live driver as a join' with 'answers a live driver strand as done with the answer `{joined: true, driver_guid}` and starts nothing' (loomcli/brokerrun.go:256-259). (2) Line 72: replace 'a live one is refused as a join' with 'a live one is answered as joined', and keep `lym loom resume` as the way forward for a driver that waits parked. (3) Line 73: `tentedStart` takes a done result whose answer holds `joined` true as a start that started nothing and answers true, and `startCmd`'s success envelope then carries `joined` and the answer's `driver_guid`; `startSuccessFields` returns a map[string]any (start.go:566), so `startCmd` can add the two keys. (4) The Create glyph of `tentedStart` at line 6: a bool result cannot carry the joined flag and GUID to `startCmd`, so change the signature to also return them, for example `(proceeded bool, joined bool, driverGUID string)`, and update line 6 and the line 73 text to match. Line 73 also feeds the card's doc.go sentence at line 92, which names the refusals; drop any live-driver refusal from it. No target change, so no overlay run is needed beyond the combined one."
  - id: F4
    severity: BLOCKING
    class: scope
    location: _lym/plan/08-loom-through-broker.md:17
    summary: "Card 8 does not carry the amendment 'Card 8's tented arbiter settles no rulings again': it edits only Call.Settle, so a tented arbiterVerb would still run the resume tail and file the deferred-findings note a second time after the host runner filed it."
    fix: "Edit card 8 in three places. (1) Edit list: add `internal/shedarbiter#Call.DeferredNote` (budget.go:131) and `internal/shedarbiter#Call.SettleRulings` (rulings.go:113) after `internal/shedarbiter#Call.Settle`; the combined overlay run over these two glyphs reported no blocking finding the baseline lacks. Neither signature changes, so no re-sign arrow. (2) Intent line 83 and 84: when `Deps.Brokered` is set, `DeferredNote` and `SettleRulings` answer no note and no error, so the tented `arbiterVerb` files no board note; and `Deps.Brokered` decodes the answer, the arbiter verb's `ok` envelope, whose keys match `loomengine.ArbiterEnvelope`'s JSON tags (line 80 says 'decodes the answer as `loomengine.ArbiterEnvelope`'). (3) The test paragraph at line 89: the brokered case of `TestCall_SpawnPath` also asserts that `SettleRulings` and `DeferredNote` answer no note; this is an assertion in the existing case, not a new test. Unverified: the JSON tags of `loomengine.ArbiterEnvelope`; I did not read them, so the fixer confirms the keys match the arbiter verb's `ok` envelope."
---

### [BLOCKING] Card 3 edits symbols the landed runner no longer starts or lists through

**Location:** `_lym/plan/03-strandbroker-client.md:20`
**Issue:** The added entry names `loomCLI.runBrokeredUngatedStart` and `Handler.brokeredRuns` as the sites, and the code agrees.
`runBrokered` (brokerrun.go:92) only dispatches, and the ungated start is `runBrokeredUngatedStart` (brokerrun.go:388), which calls `Attach` then `Run`, both of which wait and hand back no `*Run` before the run ends.
`Handler.facts` (handlerfacts.go:27) reads its runs through `brokeredRuns` (handlerfacts.go:155), where each run's request and result are read.
Card 3 still carries none of this, nor the `EndedNoResult` and `GateVerdict` mappings of `Client.List` or the test's `List` row.

### [BLOCKING] Card 7 decodes webster's answer into a type that cannot hold it

**Location:** `_lym/plan/07-webster-through-broker.md:38`
**Issue:** `runBrokeredWebster` records a map with four snake_case keys (brokerrun.go:137-142), and `websterengine.RunResult` declares no JSON tags, so card 7's decode loses `StuckReason`, `BatchesDone` and `SummaryTitle`.
The card also promises the envelope RunE writes today, which holds `fabricCommitted` and `warnings` (run.go:162-163); the recorded answer carries neither.
The in-process run now goes through `c.runAndSync` (run.go:151), which the card does not name.

### [BLOCKING] Card 8 says a live driver is refused as a join, but the landed runner answers it as joined

**Location:** `_lym/plan/08-loom-through-broker.md:71`
**Issue:** `runBrokeredLoomDriver` answers a live driver strand with outcome done and `{"joined": true, "driver_guid": <guid>}` (brokerrun.go:256-259) and refuses nothing.
Card 8's lines 71 and 72 say the opposite, and `tentedStart` (line 6) answers a bool that cannot carry the joined flag or the GUID to `startCmd`'s envelope.

### [BLOCKING] Card 8's tented arbiter would file the deferred-findings note a second time

**Location:** `_lym/plan/08-loom-through-broker.md:17`
**Issue:** The host runner's `runBrokeredLoomArbiter` runs `arbiterVerb` (brokerrun.go:222), which on a resume verdict reads the deferred-findings note, settles the rulings and files their notes before it writes the envelope it records.
The tented `arbiterVerb` runs the same resume tail over the brokered envelope.
`Call.DeferredNote` and `Call.SettleRulings` are not on card 8's Edit list and the card's `Deps.Brokered` text covers `Settle` alone, so the note is filed twice.

## Rejected

- The prior findings round 2 marked resolved stay resolved: the changes file lists only `00-overview.md`, and no changed hunk reopens them.
- Card 1, 2 and 4 to 6, 9 to 11 are not named by an added entry and sit in no changed file, so no new finding is raised on them in this incremental round.
