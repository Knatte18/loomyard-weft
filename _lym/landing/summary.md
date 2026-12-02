# dobbyengine: a chased stall covers later stalls at its place

The dobby's stall chase now sorts stall kinds into severe and slow, lets a chase cover later stalls at the same stop or row, and ends each cover with its stall.
The chase lines of the arbiter and unsettled-halt stalls name the run, what is stuck, since when and the orch's way forward.
`contracts/orchrole/role-autonomy.md`, the orch role's Chases section, lists each kind with its action and states the cover and post rules.

## What changes

- A stall takes a place when it opens: `stop-<row>-<history length>-<repeats>` for a stop, `row-<row>-<history length>` for a running child's row.
  `StallState` gains `Place` and `CoveredAt`.
- A chased stall that stands and that no pause holds covers every stall at its place that is not yet chased.
  A covered stall is recorded with `CoveredAt` and is neither chased nor posted.
- A chased idle or row-overrun stall (the slow kinds) covers only another idle or row-overrun stall.
  A question, gate, verify, halt or arbiter stall at that place is chased and, under `full`, posted as severe as if no chase had gone.
- A cover lasts only while its covering stall stands.
  Once it ends, the covered stall's chase interval counts anew from that tick, through `LiftedAt`.
- A covering stall held by a pause covers nothing once the pause lifts.
  A covered stall never chased is chased from the lift, as `liftStall` treats an unchased stall.
- `readRunStall` and `readStopStall` return every stall of a stop, not one.
  The order is arbiter, unsettled-halt, halt, then driver.
  An arbiter stall no longer shadows the unsettled-halt stall of the same stop; the cover rule replaces that precedence.
- The chase lines of the arbiter and unsettled-halt stalls give a `since <RFC3339>` time and a way forward:
  `lym loom resume`, a `goto` or a circling verb, with the escalation wording for a drive hand-back.
  At a batten run's own stop they name `lym batten run` or `lym batten goto` from the prime.
  The question, driver and `settle: orch` halt lines still give a duration in minutes.
- Under `full`, a stall of a severe kind is posted as severe one `beam.halt_chase_min` interval after its chase.
  That holds for a stall that was covered once its cover ends.
  A stall of a slow kind is chased and never posted.
- The three existing kinds keep their wall-clock intervals; the new kinds keep awake time.

## Design decisions

- Covers are computed from the recorded stalls on each tick (`coverStall`), not stored as a separate memory, so a restarted dobby never repeats a chase or a severe post.
- A record written before this change holds no `Place`.
  Such a stall covers nothing and is covered by nothing, so an old record never silences a stall.
- A chased stall leaves the severe memory when it ends, so its place covers nothing after it.
- `Place` and `CoveredAt` are `omitempty` and `omitzero` fields.
  An older binary reading a newer state record ignores them.

## To check by hand

Nothing outside the unit tests in `internal/dobbyengine/severe_test.go` was run, and no live dobby.
`TestSevereHalts_ChasePrecedence` covers an arbiter chase covering the orch halt across a restart,
an idle chase covering no later question or verify stall, an idle stall after an ended arbiter stall,
an answered question then an idle stall, an unsettled halt covered by an arbiter stall and chased once it ends,
and a question covered by a verify chase, both when the verify stall ends and when a pause lifts.
No row covers a slow stall covered by a slow chase, an ended arbiter stall followed by an unsettled-halt stall,
or a row-overrun stall's chase and its exemption from a severe post.

## Merge danger

**Door:** two-way
**Blast radius:** orch
