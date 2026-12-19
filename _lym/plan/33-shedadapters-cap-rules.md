# Card 33 — shedadapters-cap-rules

**Create:**
- `internal/shedadapters/bouncercaprules.go`
- `plan:internal/shedadapters#unconvergedFacts` -> `type unconvergedFacts struct`
- `plan:internal/shedadapters#unconvergedStep` -> `type unconvergedStep int`
- `plan:internal/shedadapters#decideUnconverged` -> `func decideUnconverged(facts unconvergedFacts) unconvergedStep`
- `plan:internal/shedadapters#undecidedFacts` -> `type undecidedFacts struct`
- `plan:internal/shedadapters#undecidedStep` -> `type undecidedStep int`
- `plan:internal/shedadapters#decideUndecided` -> `func decideUndecided(facts undecidedFacts) undecidedStep`
- `plan:internal/shedadapters#softCapFacts` -> `type softCapFacts struct`
- `plan:internal/shedadapters#softCapStep` -> `type softCapStep int`
- `plan:internal/shedadapters#decideSoftCap` -> `func decideSoftCap(facts softCapFacts) softCapStep`
- `plan:internal/shedadapters#TestDecideUnconverged` -> `func TestDecideUnconverged(t *testing.T)`
- `plan:internal/shedadapters#TestDecideUndecided` -> `func TestDecideUndecided(t *testing.T)`
- `plan:internal/shedadapters#TestDecideSoftCap` -> `func TestDecideSoftCap(t *testing.T)`

**Edit:**
- `internal/shedadapters#Bouncer.settleUnconverged`
- `internal/shedadapters#Bouncer.settleUndecided`
- `internal/shedadapters#Bouncer.softCapRule`
- `cmd/lym#fileLengthRatchet`

**Uses:**
- `internal/shedadapters/doc.go`

**After:**
- `32-shedadapters-rig`

**Intent:** Move the Bouncer's escalation cause, soft-cap and hard-cap rules into staged pure functions (D2).
`internal/shedadapters/bouncercaprules.go` (new) declares three decide functions with their fact structs and step types;
none makes a gate, verify-tree, git or file call or holds a duration literal.
Each fact struct carries the reads its caller has made so far, each with a flag saying it ran and a read's failure as a value; each step either names the next read or ends the settle.
Each caller asks, makes the read or effect the answer names, records it and asks again; every read, seam call and write keeps the branch and the order it has at the merge base.

`decideUnconverged`, for `settleUnconverged`: an unreadable decision file degrades; no decision file takes the undecided path;
a recorded continue asks for the hard-cap read, then retires and escalates with cause hard-cap at or past the cap, or returns the budget-marked Stuck below it;
a settled accept degrades; a pending accept passes through `acceptRound`.
At the hard cap `retireContinue` runs before `escalate`, so the escalation record is read inside `escalateRecording` after the retire, as now.
Below the cap the `Bounces` seam is read only when the decision's cause is not budget, as now.

`decideUndecided`, for `settleUndecided`: the caller reads `budgetReached`, then `atHardCap` only when the budget is not reached, then the escalation record, as now.
The steps then follow the merge base's order: in an open window, read the blocking detail and escalate with cause budget on one;
with the soft cap reached, auto-accept on, a harvest, no escalation record and no failed record read, read the live red detail through the `LiveRed` seam and escalate on red, else record the automatic accept;
read the stalemate and escalate on one; outside the window with no escalation record and no failed record read, read the redeferred carried detail and escalate on one;
an open window or a CIRCLING verdict over an existing or unreadable record escalates with cause budget; an open window runs the soft-cap rule; a CIRCLING verdict escalates with cause circling; otherwise the round continues.
A round whose escalation record exists replays to its recorded Awaiting through the same step, as now.

`decideSoftCap`, for `softCapRule`: an unreadable review, then an unreadable ledger, escalates with cause budget;
a ledger with no design-wrong key reads the live red detail and escalates on red, else records the automatic accept;
at or past the hard cap, read after that, it escalates with cause hard-cap; a CIRCLING verdict escalates with cause circling;
from round 2 it reads the previous round's decision, and the previous ledger only after a recorded continue, escalating with cause budget on a failed read and with cause circling on a design-wrong key open in both; otherwise it records the automatic continue.
The design-wrong key sets come from `designWrongKeys` in the caller; the fact struct carries the keys.

The three tests are `tier0` tables, `t.Parallel`, about 0.1 seconds each in one `tier0` run.
Each row builds its fact struct and asserts the step: one row per step, plus the window opened by the hard cap alone, a harvest against a replay at the soft cap, the hard-cap retire path,
and an unreadable escalation record, which reaches neither the automatic accept nor the redeferred escalation.

`internal/shedadapters/bouncer.go` ends at or under its `fileLengthRatchet` entry of 2272:
the ordered rule lists in the doc comments of `settleUndecided` and `softCapRule` move to the decide functions' doc comments, and those lines, with the branch conditions, pay for the ask-and-act loops.
The entry is lowered to the file's new `wc -l` only when the file shrank.

**ImpactSummary:** Three Bouncer methods call new pure functions between unchanged reads; settle outcomes, records and seam order are unchanged; no ratchet entry rises.
