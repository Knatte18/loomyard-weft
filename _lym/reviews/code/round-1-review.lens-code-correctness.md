```yaml
lens: code-correctness
outcome: reported
```

Task: run the code-correctness lens over every function and branch the diff adds or changes.

**List**

| Function / branch | Case run | Result |
| --- | --- | --- |
| `callerOf`, piecer branch | `""`, unparsable name, `ly:piecer`, `ly:piecer-2`, `ly:beam:piecer`, `ly:piecer-1`, `ly:piecer-x` | correct: the first four piecer forms read as piecers, the last two as plain agents, which `NumberRole` never forms for a piecer |
| `refuseOutsideOwnReach`, `c.piecer` | own run; another slug; empty slug; not found; read error | correct; an empty slug never matches, and a read error is wrapped and named |
| `refuseCaller`, piecer wrapper | read fails and sandbox says no, errors, or permits | correct; the read failure stays visible, and only `underBeam` or `piecerRun` runs per call, so `readErr` is never overwritten |
| `refuseCallerIn`, `piecerRun` closure | prime dobby (slug `""`), beam dobby, foreign sandbox hub with no such worktree | correct; `state.ReadJSON` creates no directory, so the foreign hub finds nothing and falls to the sandbox check |
| `DobbyStatePath` / `namedDobbyBeamDir` / `TriageRecordPath` | empty slug, beam slug, `PrimeWithoutGit` failure, anchor read failure | correct; same path as `DobbyGeometry.StatePath`, and triage behaviour is unchanged |
| `PiecerRun`, absent or undecodable record | no file; malformed JSON | correct; finds nothing, and the decode failure is logged by `ReadState` |
| `PiecerRun`, record without `strand` | entry written by an older binary | correct; `Strand` is empty and a piecer caller's name never is, so it is refused |
| `PiecerRun`, owed-line entry | old entry owed, new piecer reuses the name | correct; returns the new run |
| `PiecerRun`, two entries with one name, neither owed | ended piecer not yet settled, new piecer reuses the name | **wrong**, F1 |
| `startPiecer`, `StartNamed` error | start fails | correct; returned, nothing recorded, stop goes to the orch |
| `startPiecer`, record write fails | `UpdateState` error | correct; strand stopped, error returned |
| `startPiecer`, window between start and record write | piecer calls a verb at once | acceptable; one local write follows the return of `StartNamed`, and the piecer needs a model turn first |
| `PiecerState.Strand` through hand-on, attempts and drop updates | each mutates by slug and key | correct; `Strand` is kept |
| `NamedAgentShuttle` | `runnerAgentShuttle` in both deps | correct; `go vet` passes |

**Findings**

F1. MEDIUM, `design`, `internal/dobbyengine/piecer.go:680` (`PiecerRun`)

Summary: a live piecer is refused its own run while an ended piecer's unsettled entry still carries the same strand name, because two matching entries read as "none found".

Steps that reach it:
1. Piecer A, `ly:piecer`, works on run X. It writes a verdict that does not read, such as a verb the table did not open.
2. A's output file exists, so its run ends as done and `finalize` removes its strand (`internal/shuttleengine/wait.go:2083-2085`). The name `ly:piecer` is free.
3. A's entry stays with an empty `OwedLine` until its deadline, ten minutes by default (`internal/dobbyengine/piecer.go:448`).
4. A stop of run Y starts piecer B. `NumberRole` sees no holder and names B `ly:piecer` (`internal/reedengine/strand.go:251-258`). B's entry is appended.
5. B runs `lym tender pause Y --hold`. `PiecerRun` collects X and Y, so `len(runs) != 1`, and B is refused as if no record named it.

- A piecer whose session died reaches the same state: its own-window strand is removed (`wait.go:2118-2152`), or reed reclaims the dead un-numbered name (`strand.go:272`), and its entry waits for the deadline.
- A readable verdict gives a window of one tick, since `runNotices` and `knockOffs` start piecers before `piecerStep` settles the old ones (`internal/dobbyengine/loop.go:878-880`).
- It is also refused when both entries name the same run, such as a run notice and a chase of one run.

The refusal fails safe, with no wider reach, but it breaks "a piecer may pause, hold, resume and revive the one run it was started for".

Fix: reed gives a name to one held strand at a time and `startPiecer` appends, so the last entry carrying the name is the live piecer's. Have `PiecerRun` take the last entry whose `Strand` equals `strand`, and return found only when that entry's `OwedLine` is empty. Change its doc comment, which says more than one match finds nothing. Add the case to an existing test: an older unsettled entry of another run with the same `Strand`, placed before the live one. The existing record in `TestPauseAndResume_ApplyTheCallerRules` can hold it.

No other findings.

**Tool calls**
- Read `state.ReadJSON` and its lock use: the context lacked whether reading an absent `.lym/beam` directory errors or creates it.
- Read the dobby's tick order and shuttle's `finalize`: the context lacked when an ended piecer's strand, and so its name, is released relative to its entry.

No throwaway repository was created.
