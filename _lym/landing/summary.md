# Drop review escalation and halt forwards the run has already left

The orch could be asked to settle a review round that something else had already settled.
`lym loom circling accept` then refused with "not awaiting", or a run-watch line named a halt the run had left.

- The autonomy module now reads the run's state again before it forwards.
  It drops a review or budget escalation whose run has left the stop, and a run-watch halt line whose run is no longer halted.
  A drop mails nothing and is recorded as a hub event.
- A late `circling accept` on a round already accepted, on a run not awaiting at a Bouncer row,
  now answers ok with `settled: true`.
  It records nothing and needs no `lym loom resume`; `contracts/orchrole/role-run-calls.md` tells the orch so.

## Design decisions

- An escalation is dropped when the run no longer awaits, or when its status records a halt key other than the stamped one.
  A status with no halt key is judged by state alone.
  A run with no status counts as having left the stop.
- A halt line stays while the run is blocked, failed or awaiting, even if that is a later halt than the one the line tells.
- Questions are never dropped, since the asker waits for an answer.
  A state read that fails lets the item go out.
- The late `accept` judges only the latest round of the newest Bouncer row in the run's history.
  An unescalated round, a `continue` decision or a failed read keeps the refusal, and so does a late `continue`.

## Limits

- The re-check is in the autonomy module only.
  A post that goes straight to the orch because the module is down or its tick record is stale is not filtered.
- A late `accept` on a run that is now blocked at Finalize takes the Finalize halt path and gets no `settled` answer.
- A late `accept` on a run that now awaits at a later Bouncer row gets no `settled` answer either.
  It takes the normal path and acts on the round awaiting there.

## To check by hand

- Escalation drop and stop identity, in `settledStop` in `internal/autonomyengine/settled.go`:
  the stop is identified by its halt key, and a status with no halt key is judged by state alone.
  Confirm that an escalation for another stop may go out in that case.
- Late accept and older Bouncer rows, in `answerSettledAccept` in `internal/loomcli/circling.go`:
  only the newest Bouncer row in the run's history is judged, never an older row's accepted round.
  Confirm that row is the right one to judge.

## Merge danger

**Door:** two-way
**Blast radius:** orch
