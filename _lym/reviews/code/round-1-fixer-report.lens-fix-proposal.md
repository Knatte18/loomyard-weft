```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out as proposed (F1–F7, F9), looking for a concrete case where a proposal is wrong.

**Finding 1 (MEDIUM): the new doc sentence overstates what the F5 change does.**
- Changed text: `internal/gatecli/doc.go`, the added "A run kept here because the farm went down while it waited prints that instead, and its record keeps the last weighing of both machines."
- Together with `placed`'s `granted.cause = "the farm is no longer up"` and the retained-`last` rule in `placeTier`.
- Case:
  1. A run waits locally, so its kept weighing picked `local`.
  2. The farm goes down and the later weighings have no farm, so `last` stays as it was.
  3. The local grant arrives, and `placed` sees `choice.Machine == "local"`, so no cause is set.
  4. `placeRun` prints `localPickLine`: "expects it to finish here in X and on the farm septim in Y".
  5. That line quotes a farm finish for a farm that is no longer up, and the doc sentence says the opposite.
- The "no longer up" cause appears only when the kept weighing picked the farm.
- That is the run that moved to local because the farm went down, so a run that waited locally the whole time never gets the "no longer up" text.
- The reviewer's F5 fix says the cause is set "when the grant came with the farm down".
- `placeTier` never passes `farmUp` to `placed`, which the review itself flags as unverified.
- The proposal as carried out therefore keys on the picked machine, not on the farm being down.
- No test pins the farm-down-while-waiting-locally case. `TestPlaced_…` covers only the two `Machine` values.

No other findings: I built cases against F1 (`current.record`), F2 (the `Own` and `Waiting` fields), F4 (the rerun `notePlacement`), F6 and F3's row expectations, and found no break.

Throwaway repositories created: none.

Further tool calls: none; my context already held every changed file.
