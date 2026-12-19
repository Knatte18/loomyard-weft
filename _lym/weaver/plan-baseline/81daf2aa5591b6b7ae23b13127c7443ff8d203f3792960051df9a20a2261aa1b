# Card 4 — reedengine-recorded-session-stages

**Create:**
- `plan:internal/reedengine#recordedSessionToProbe` -> `func recordedSessionToProbe(recorded PaneGeneration, ownSession string) bool`
- `plan:internal/reedengine#recordedSessionListedOn` -> `func recordedSessionListedOn(listed string, listErr error, recorded PaneGeneration) bool`
- `plan:internal/reedengine#classifyProbedSession` -> `func classifyProbedSession(recorded, probed PaneGeneration, probeErr error) recordedSessionVerdict`
- `plan:internal/reedengine#TestClassifyRecordedSession` -> `func TestClassifyRecordedSession(t *testing.T)`

**Edit:**
- `internal/reedengine#Engine.classifyRecordedSessionLocked`

**Uses:**
- `internal/reedengine/doc.go`

**After:**
- `1-reedengine-verb-family-call-tests`

**Intent:**
D2's live, foreign or unprobeable classification inside `classifyRecordedSessionLocked` in `internal/reedengine/generation.go`
splits into three staged pure functions, one per read, since each read depends on the decision before it (D2).

- `recordedSessionToProbe` decides, before any read, whether the recorded name needs a look:
  an empty name or the engine's own session name needs none.
- `recordedSessionListedOn` decides from the `list-sessions` answer and its error whether the recorded name is listed:
  an errored listing reads as no reachable server, so nothing is listed; otherwise `sessionNameListed`'s whole-line exact match decides.
- `classifyProbedSession` decides the verdict from the probe's answer:
  a probe error is `recordedSessionUnidentifiable`; a probe of another incarnation is `recordedSessionAbsent`, a legitimate namesake;
  the same incarnation is `recordedSessionLive`.

`classifyRecordedSessionLocked` keeps its two reads, `list-sessions` and then the `display-message` probe, in that order and under the same conditions,
and asks the three functions between them; it still returns the probe error beside the verdict.
Card 1's `TestServerVerbs_TmuxCalls` pins the calls in order and passes unchanged.

`TestClassifyRecordedSession` (tier0, `t.Parallel`) holds one table per stage over built `PaneGeneration` values and literal listings:
empty name, own name and another name for stage one;
an errored listing, a listing holding the name, one holding only a name it prefixes (a sibling worktree), and an empty listing for stage two;
a probe error, a different incarnation and the same incarnation for stage three.
Expected values are literals.
The plan tier0 budget: it adds about 0.05 seconds to one tier0 run.

**ImpactSummary:** one method of `generation.go` delegates its three decisions to new pure functions; its callers `refuseLiveForeignSessionLocked` and the lifecycle abandonment report see the same verdicts and errors.

**Commit:** 4: reedengine: classify a recorded session in staged pure functions with a table
