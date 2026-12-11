```yaml
lens: fix-code-correctness
outcome: reported
```

Checked the correctness of the F1 change set: the GUID lookup in `codeRunTentAccount`, the new `strandTentAccount`, `findOpenSession`, the `findRunByStrand` change, and the test rows.

**[MEDIUM] Skipping directories with no record weakens the warning `FindRun` gives every caller, and changes what a revival does in the same case**

- **Changed text:** `internal/shuttleengine/rundir.go#findRunByStrand`. A directory with no `run.json` is no longer counted as unreadable. The new doc line says such a directory "holds a run that is still starting, or the kept manifest copies".
- **What goes wrong:** there is a third case the doc line leaves out, and in it the old count was the guard.
  - The comment in `internal/shuttleengine/run.go` at about lines 757–760, in `launch`, describes it. A process killed between `AddStrand` returning and `saveRunState` completing leaves a live pane in reed's strand table, and no `run.json` names its strand GUID.
  - Before this change, `FindRun` on that GUID returned the hedged miss: "could not be read … its agent is still in its pane".
  - Now it returns a plain "no run found". The test comment in `rundir_test.go` at about lines 204–207 says operator verbs such as Interrupt and Send wrap that plain miss as "%q is not a shuttle strand", which sends the operator away from an agent that is still live.
  - `FindRun` has about 20 callers across `session.go`, `stop.go`, `await.go`, `usagelimitwait.go`, `conditionedsend.go`, `tentingrestart.go`, `gatefixer` and `websterengine`. The change reaches all of them, which the review never asked for.
  - A revival in that same case used to refuse. It now gets a clean miss, falls through to the opened-session lookup, and ends on `NextTentAccount()`. That is a fresh account, not the one `prepareLaunch` recorded in the run directory.
- **Suggested fix:** leave `findRunByStrand` counting directories with no record. Make the tolerance local to the account lookup instead: have it tell an absent record apart from a corrupt one, or skip absent ones only in that path.

No other findings:
- `codeRunTentAccount`:
  - An empty name goes to `NextTentAccount`.
  - A reed state that does not parse returns `LoadState`'s error unwrapped, which names `lym reed down`.
  - An absent state goes to `NextTentAccount`.
  - Reed enforces unique strand names (`internal/reedengine/strand.go:230`), so taking the first match by name is sound.
- `findOpenSession` returns on the first GUID match, unreadable records are still counted, and every caller of the changed signature compiles.
- The four rows added or changed fail against the defect each guards:
  - **Stale row:** with a lookup by name, newest running record wins, so `run-a` is picked and the line gets `onDefault`.
  - **Opened row:** with no GUID match in `findOpenSession`, `tok-a` sorts first and is picked, giving `onDefault`.
  - **Unreadable-reed row:** fails once the reed error is ignored.
  - **Rundir row:** fails once absent records are counted again.

Tool calls beyond my context:
1. A grep for callers of `findRunByStrand` and `FindRun`, and for reed's rule on unique names, to see who the changed behaviour reaches. My context did not list them.
2. `sed` on `run.go` lines 716–800, for the start order of `AddStrand` and `saveRunState`, which my context did not show.

I created no throwaway repository.
