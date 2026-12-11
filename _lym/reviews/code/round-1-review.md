---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-scope
    location: internal/autonomyengine/settled.go#settledStop
    summary: An escalation whose round is already settled still goes out when the run has since come to await again at a later round or another Bouncer row, because only the run's state is compared, never the stop the stamp names.
    fix: "Make the escalation check compare the stop as well as the state. In internal/beamcli/dobbyautonomy.go#pairRunState, also return the halt key of the stop the run stands at, which is the newest entry of status.History's HaltFacts.Halt (shedengine.HistoryEntry embeds shedengine.HaltFacts; internal/shedengine/status.go:141-157). Widen Deps.RunState in internal/autonomyengine/module.go to return that key, and update its doc comment. In settledStop, for a run post or run notice stamped as a review or budget escalation, treat the item as settled when the run is not awaiting, when it has no status, or when the key it returns is not empty and differs from the stamp's halt field (readHaltStamp in internal/autonomyengine/held.go already reads it as stamp.halt; sheddriver's haltStamp writes the same HaltFacts.Halt value, internal/sheddriver/stopidentity.go:298 and :325). Leave the run-watch halt-line check on state alone, since the record asks only that the run no longer be halted. Add one row to TestModule_DropsAForwardWhoseRunLeftItsStop: the run awaits, but under a different halt key from the one the escalation names, and the item is dropped. Update the summary's design-decision bullet that says only the state is compared, and the autonomyengine doc.go paragraph, so both say the escalation's own stop is compared. Unverified: that every awaiting status written at a Bouncer escalation carries HaltFacts.Halt on its newest history entry. An empty key must therefore fall back to the state-only check rather than drop."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/circling.go#answerSettledAccept
    summary: When the newest Bouncer row's latest round holds no escalation, for example a round settled by continue followed by a clean round, the loop goes on to an older Bouncer row and answers ok settled naming that row's accepted round, not the refusal the change keeps for a round settled by continue.
    fix: "In answerSettledAccept, judge only the newest Bouncer row in st.History. When deps.escalationFacts reports found false for that row, return false (the caller refuses as before) instead of continuing to older rows. The skip of non-Bouncer rows and of rows already seen stays as it is. Update the doc comment's opening, so it names the latest round of the newest Bouncer row in the run's history and that round being an escalated round accepted. Add one row to TestCirclingVerb_Refusals in internal/loomcli/circling_test.go: an accept on a running run whose history holds an older Bouncer row with an accepted escalation and a newer Bouncer row whose latest round has none, expecting \"not awaiting\". The circlingFake's escalationFacts must return per-subdir facts for that row. Unverified: whether circlingFake already supports per-subdir facts. If it does not, extend the fake in circling_test.go. Also unverified: that the new row fails before this fix."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/orchrole/role-run-calls.md:81
    summary: The orch's instructions for circling accept tell it to follow every accept with lym loom resume and never mention the new ok answer with settled true, which needs nothing more.
    fix: "In contracts/orchrole/role-run-calls.md, after the line that says to settle with `lym loom circling accept <slug>` and `lym loom resume` (line 81), add one line: an accept answered ok with `settled` names a round that is already settled, so no resume follows it."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: The blast radius autonomy names less than the diff can break, since the diff also changes what lym loom circling accept answers, the loom verb the orch settles rounds with.
    fix: "In _lym/landing/summary.md, under ## Merge danger, change the line `**Blast radius:** autonomy` to `**Blast radius:** orch`, the one role both changed paths, the forward and the circling accept answer, serve."
---

### [MEDIUM] An escalation for a settled round goes out once the run awaits again at another stop

**Location:** `internal/autonomyengine/settled.go#settledStop`

**Issue:** The board entry asks the module to drop an escalation "When the round is no longer awaiting".
`settledStop` compares only the run's shed state with `awaiting`.
After a round is settled and the run goes on, the run can come to await again at a later round or another Bouncer row, for example by escalating the next round.
An earlier escalation that is still queued then passes the check and reaches the orch.
The orch can then settle the round now awaiting from the brief of an older round, because `circling accept <slug>` names no round.
The stamp carries `halt: <key>`, which `sheddriver` makes distinct for every stop (`internal/sheddriver/stopidentity.go:298`, `internal/shedengine/status.go:155-157`), so a comparison is within reach.
The change description's bullet "The escalation check compares the run's state only, not the row" is the writer's own claim, and no ruling settles it.
Settles focus entry 1.

### [MEDIUM] A late accept can be answered as settled for the wrong row and round

**Location:** `internal/loomcli/circling.go#answerSettledAccept`

**Issue:** `ReadEscalationFacts` reads only a run directory's latest round (`internal/shedadapters/escalationfacts.go:66-78`).
Take a Code-Bouncer round that escalated and was settled by continue, followed by a clean round.
The latest round of that row then has no escalation record, so `found` is false and the loop goes on to older Bouncer rows.
If an earlier Plan-Bouncer escalation was accepted, the verb answers ok `settled`, naming Plan-Bouncer and its round.
The late accept was aimed at the Code-Bouncer round settled by continue.
The change description says such a round gets "the same refusal as before".
Settles focus entry 5 for the history walk.
The facts the walk reads do belong to the row's latest round.

### [LOW] The orch's role text never names the settled answer

**Location:** `contracts/orchrole/role-run-calls.md:81`

**Issue:** The role text pairs every `circling accept` with `lym loom resume` and treats only a refusal as a stop to investigate.
The new settled ok deliberately carries no resume hint, and nothing in the orch's instructions says so.

### [LOW] The blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md#Merge danger`

**Issue:** The diff changes two paths: the autonomy module's forward, and the answer of `lym loom circling accept`, a loom verb.
`autonomy` covers only the first, while both serve the orch.
The `two-way` door holds.
The diff changes no record or board format, no config meaning and no pushed artifact, and the drop is a hub event of the existing shape.

## Rejected

- code-correctness finding 1, its halt-line half: the board entry asks only that a halt line be dropped once "the run is no longer halted", and the state check matches runfsm's Halted mapping (`internal/runfsm/state.go:93-104`). The escalation half is kept as F1.
- code-correctness finding 3 (an ok settled for a run now blocked or failed at another row): after an accept the run resumes and can halt at a later row before the late accept arrives, which is the race the record asks to answer with an ok. The note names the run's state and row, and the new halt reaches the orch through its own forward.

## Notes on the focus entries

- Focus 2: `pairRunState` reads the pair's `SelfRunID` status, which is the child's status. That is the same record `arbiterHoldsChildStop` (`internal/beamcli/dobbyrunwatch.go:61`) reads and runfsm's Halted derives from. The escalation stamp is the child's hand-back. Not a defect.
- Focus 3: dropping a run with no status is intended, and the code, its comment, the test row and the change description agree. An error, including a pair that does not resolve, sends the item out. `autonomyengine/doc.go`'s "a state that does not read" names the error case. Not a defect.
- Focus 4: `RunWatchHalt` matches `watchLine`'s `<prefix> <slug>: <run>;` opening, slugs are kebab-case, and its standing states match runfsm's Halted mapping. Not a defect.
- Focus 6: both tests drive the real `Hand`, mailbox tick and `circlingVerb`. The added Refusals rows still assert "not awaiting". The tables are one test each, as the record asks.
- Focus 7: the docs and help text describe the coded behaviour, apart from what F1 and F2 change.
