```yaml
lens: code-scope
outcome: reported
```

Task: trace every change in the diff to the board entry's goal points, and every goal point to the changes that build it (lens `code-scope`).

**Decisions**

The answer key is the decision record alone. It has no `Added after Discussion` entries and no rulings.
- G1 (fault 1, first Expected point): the check has room for a busy machine, or a timed-out check is retried as a transient failure.
- G2 (fault 2, second Expected point): a check ended by its deadline says so, with the limit and the time used.
- G3 (fault 2): the way forward no longer says to make a runnable binary runnable.

**Per change**

| Change | Traces to |
| --- | --- |
| `checkTimeout` 30 s to 2 min, with its comment (`internal/tenting/tenting.go:273-276`) | G1, the "room" alternative |
| `runCheck` reads the context's deadline and names the limit and the time run (`tenting.go:924-929`) | G2 |
| The end log line gains `ran` (`tenting.go:918-922`) | G2; the entry notes that no log line shows the deadline as the cause |
| `ErrCheckTimedOut` (`tenting.go:290-291`) | G2, and G3 needs it to tell the cases apart |
| The probe-lock wait error wraps `ErrCheckTimedOut` (`tenting.go:860-862`) | G3; this error also fell through to the "make the lym binary runnable" text |
| `checkStart`'s timed-out branch and its doc comment (`internal/shuttleengine/tenter.go:191-192, 211-213`) | G3 |
| `checkLimit`, `timeLimit()` and the `WithCheckLimit` test export | Forced by the G2 test, since `PATTERN-test-speed` wants the limit in a field or parameter |
| `TestConfinement_CheckLineEndedByItsLimit` and its file header | Forced by G2 |
| The `ATimedOutCheck…` row in `TestRunner_StartsSessionsInTenter` | Forced by G3 |
| Doc comments on `Check`, `CheckLine` and `runCheck` | Forced by G2 and G3 |

**Per decision**
- **G1:** built by the new limit. The entry joins its two remedies with "or", so the missing retry is no gap.
- **G2:** built by the `runCheck` error, the sentinel and the log field. Every check start goes through `runCheck`, so `Check`, `CheckLine` and `CheckSockets` all report it.
- **G3:** built by the `checkStart` branch for the probing check, the one path that gave the wrong advice.

**Findings**

None. Every change traces to a goal point or is forced by one, and every goal point is built.

**Outside this lens**
- A timed-out socket check still ends with "fix what the error names, then start it again" (`tenter.go`, after `seams.reachSockets`), not the less-busy way forward.
- `docs/research/area-trial-lyt-steps-4-7.md` lists this fault as a finding, and its preamble still says "nothing has yet acted on the study". `PATTERN-research-preamble` covers that case.

**Tool calls:** none. No throwaway repository was created.
