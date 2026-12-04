```yaml
lens: fix-way-forward
outcome: reported
```

Lens: fix-way-forward. I checked every refusal, step, row and test the fix added to `_lym/discussion/decision-record.md` to see whether it can be carried out and whether it leads to progress.

**MEDIUM: at `full`, the way forward out of a `held` accept can no longer be taken.**
- Changed text: D3's new `held` verdict ("nobody takes it, and the orch holds the run"), used at `full` in the two accept rows. Also the new row "set beam.autonomy … | operator | operator | operator" and the new Bound line.
- Summary: today the `full` accept refusal sends the run on by having the task's level read below `full`. After the fix, only the operator may change beam.autonomy, and D3 says "An `operator` cell at `full` is no ask". So at the hard cap, nothing in the record gets the held run to the operator, and the run cannot move.
- Evidence:
  - `internal/loomcli/circling.go:69`, `circlingWayFull`: "at or past it the round waits for the operator, and an accept passes only once %s reads as a level other than full for the task".
  - D1: "`full` … the orch never asks the operator, and only a severe halt reaches them".
  - D4 requires the refusal to name "the table's verdict and its way forward", but the way forward that verdict leaves is a write only the operator makes, and nobody asks the operator at `full`.
  - The Bound says only that no orch write "raises a level", yet the row also stops the orch from lowering one.
- Closing it takes one of two changes: say how a `held` run reaches the operator at `full` (for example as a severe halt), or let the orch lower a task's level, which the Bound already treats as harmless.

**LOW: D6 names a step for the hub orch that the new triage-key row stops it taking alone.**
- Changed text: the D3 row "set beam.triage_cadence, beam.triage_types, … | operator | operator | operator".
- Summary: D6 still reads "the operator or the hub orch sets loomyard's triage_types … in the prime's beam.yaml". Under the new row the hub orch may make that write only on the operator's word, and at `full` it does not ask. So the step D6 names for the hub orch cannot be carried out alone.
- Evidence: D6 line 137 against the D3 triage-key row and the sentence "An `operator` cell at `full` is no ask".

I checked these and found nothing:
- **D7's own-orch post:** a seam that posts to one worktree's orch without walking up already exists (`orchcli.NotifyOrchAt`, `internal/orchcli/notify.go:126`), so both the post and the "beam orch down" test can be built.
- **D8's due trigger, chain-read carry and read set:** each case reaches a later tick that either lists the note or holds it.
- **The D4 criterion and the D2 local-carry mail:** both can be met from the states they name.

No throwaway repositories were created.

Tool calls:
- Grep of `circlingWayFull` in `internal/loomcli` and of the `Notify*` functions in `internal/orchcli`: my context had neither the `full` refusal's way-forward text nor the list of orch post functions.
