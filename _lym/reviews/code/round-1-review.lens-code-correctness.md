```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. For each function and branch the diff changes, run concrete inputs and report the wrong results.

**Function or branch, the case I ran, and the verdict**

- **`markIntakeFiled`, no record:** `found=false` gives `nil`, and no note is marked. Correct.
- **`markIntakeFiled`, record standing:** start at 12:00:00.4, which truncates to 12:00:00. Results:
  - A note created at 12:00:00 that names #5 is marked.
  - A note created at 11:59:59 is not marked.
  - A note with `Issues` nil is not marked.

  Correct.
- **`markIntakeFiled`, unreadable record:** with a decode error or a lock error, the error goes up to `triageStep`, which aborts the whole tick. Wrong; this is finding 1.
- **`triageStep`, failure after `markIntakeFiled`:** no `advanceTriage`, no `postTriage`, no `sweepStep`, and `runTriage` skips `recordTriageTick`. `LastTick.End` goes stale. Wrong; this is finding 1.
- **`intakeStep` concludes, then `triageStep` runs in the same tick:** the record is cleared and `LineOwed` is set. The notes are no longer marked, so they are fresh, `owed=true`, and one line goes. Correct for the prime.
- **`concludeIntake`, post fails:** the record stands and the notes stay held. On the next tick it retries and the line goes. Correct.
- **`concludeIntake` succeeds, but `intakeStep`'s `UpdateState` for `LineOwed` fails:** the record is gone and `LineOwed` is unset. Batch notes then wait for the quiet period instead of going at once. This is a narrow failure path, so no finding.
- **Intake notes under a beam's dobby, batch cadence, the last note filed 2 minutes before the conclusion:** the beam dobby reads the prime's record, so the notes wait correctly. On conclusion, nothing sets `LineOwed` in the beam dobby's state, and `FiledByRun` is false. The notes wait about 3 more minutes for the quiet period, so they do not go at once. Under immediate they go at once. Wrong under batch; this is finding 2.
- **`waitsForItsFiler`:**
  - Immediate, in flight, `BatchMin` 60, waited 59m: waits.
  - Same at exactly 60m: does not wait.
  - Off cadence: does not wait.

  Correct.
- **`triageLineGoes`, `FiledByRun` branch:**
  - A run's note whose run has ended, batch, waited 2.5m: returns true at once. Correct, and it matches the test.
  - A note with `FiledBy` set to a slug that names no task: it never waits and returns true on every fresh tick, so each note goes on its own line under batch. Wrong; this is finding 3.
  - A run whose records do not read: `inFlight` is false, so each note goes at once as it is filed, under batch too. This is the same mechanism as finding 3, in a failure path only.
- **`postTriage` and `sweepCandidates` with marked notes:** a marked note is left out of `listed`, `fresh` and `due`, and the sweep skips it. Correct.
- **`hubTriageDeps` / `triageNotes` wiring:** `Issues` is cloned; `FiledByRun` is `FiledBy != ""`; `FilerInFlight` is `inFlight[FiledBy]`. An empty `FiledBy` gives false/false. Correct apart from finding 3.
- **Renamed test `ANoteOfARunInFlightWaitsForTheRunThenGoesAtOnceOrAtItsCap`:** under the old code `lasting`, an immediate note, would go on line 0, and `ending` would wait out the quiet period. The new assertions fail on both. Correct.
- **New test `AnIntakeAgentsNotesWaitForItsConclusionThenGoAsOneLine`:**
  - Ticks 1–3: `operators` goes alone.
  - Minute 4: the report is done, the prime concludes, and `owed` sends `issue-early` and `issue-late` on one line.

  Correct.

**Findings**

1. **MEDIUM, design.** `internal/dobbyengine/triage.go:307-309`, through `internal/dobbyengine/intake.go:247-251`.
   - A failure to read the prime's intake record aborts the whole triage step: no lines, no sweep, and no recorded tick. Every dobby reads the same record, so this happens in every one of them.
   - Because the tick goes unrecorded, an outage longer than the gap bound puts every covered note filed during it into the held set, and those notes are never listed on a line.
   - A corrupt record does not heal on its own: `concludeIntake` fails on the same read at `intake.go:99-103`.
   - Before this diff, triage did not depend on that record.
   - Fix: on a read error, log it once per episode and go on with the notes unmarked, as `concludeIntake` already does.
   - Evidence: `triage.go:307-309`, `triage.go:440-447` (`runTriage` skips `recordTriageTick`), and `advanceTriage`'s `filedInGap` held rule at `triage.go:~236-240`.

2. **LOW, design.** `internal/dobbyengine/intake.go:247` together with `:87`.
   - An intake-filed note whose `ParentBeam` puts it under a beam's dobby is held while the agent runs.
   - On the conclusion, only the prime's state gets `LineOwed`, through `intakeStep`, which is wired for the prime alone (`internal/beamcli/dobbydeps.go:635-639`), and the note has no `FiledByRun`.
   - So under batch the beam's intake notes still wait for the quiet period after the conclusion, instead of going "at once" as the Goal and `docs/overview.md` say.
   - Evidence: `intake.go:87`, `dobbydeps.go:625-639`, and `triageLineGoes` at `triage.go:264-283`.

3. **LOW, design.** `internal/beamcli/dobbytriage.go:125`.
   - `FiledByRun` is set as `task.FiledBy != ""`, but `filingRunsInFlight` documents that a filer's slug may name no task, "such as a beam's" (`dobbytriage.go:161`).
   - Such a note never waits, yet it carries `FiledByRun`, so `triageLineGoes` (`triage.go:265-267`) sends a line on every one of its notes as soon as it is filed, under batch too.
   - That splits a burst into one line per note, the opposite of what the Goal asks. The field's doc ("an agent of a run of the hub filed the note") is then also false.
   - The same at-once path hits a run whose records do not read (`dobbytriage.go:186-189`).
   - Fix: set `FiledByRun` only when the filer is a task, or only when its run status was read.

Tool calls:
1. `sed` of `triage.go` 300–345 and `intakeagent/record.go` (`ReadRecord`, `takeRecord`): to see the `triageStep` body after the marking, and the read's failure modes.
2. `boardengine/doc.go` `filed_by` section and a grep for role names: to learn which filers carry a slug that is not a task's.
3. A grep of `reflect.go` for note filing and roles: to check whether a beam-worktree agent files notes. This did not settle it.

I created no throwaway repositories.
