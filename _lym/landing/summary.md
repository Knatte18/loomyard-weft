# runpusher: check the start conditions in one flow over one hub

`TestNewDeps_ConditionsStopOnAHandOverMarkOrARefusedPush` copied a hub and added a pair for each of its cases,
which made `internal/runpusher` costly in the processes and git calls its tests start.
It now builds one hub and pair and runs its cases over them as ordered steps.
Only that test file changes.

The package's figures with all its tests run on the farm, before and after:

| Figure | Before | After |
|---|---|---|
| Processes | 410 | 187 |
| Git calls | 406 | 183 |
| Top-level tests | 24 | 24 |

Design of the flow:

- Each step clears the code branch's failed-push record, the hand-over mark and the beam after its check,
  so the next step starts from a pair nothing stops.
- The auth refusal runs ahead of the hand-over mark step.
  `Conditions()` reports a standing refusal before a mark,
  so a record that failed to clear fails the mark step instead of being overwritten unnoticed.
- The records-branch refusal runs last, since its refusing hook and record stay.
- A failed step ends the flow, and the steps no longer run in parallel.
- The `PauseHolds` checks for the pair and the prime run once, before the steps.

## Merge danger

**Door:** two-way
**Blast radius:** runpusher
