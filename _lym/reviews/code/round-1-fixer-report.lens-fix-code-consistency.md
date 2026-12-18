```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix's change set agrees with its surroundings, set by set.

**Unchecked sets:** none. I searched the F1 set (blocked-halt sites and `HaltReport` writers and readers) and the F3 set (`logTail` callers). The F2 and F4 premises are each a single site.

**Findings**

1. **LOW**, `internal/shedengine/run.go`, `StepResult.HaltReport` doc: the added reroute-cap sentences contradict an older line in the same comment.
   - The older line reads "At a Stuck verdict's own row it is the producer's own reason, trimmed, set only when the producer gave one."
   - A reroute-cap halt also blocks at the Stuck verdict's own row (`Next: st.CurrentProducer`).
   - There `HaltReport` is not the bare reason: it is the halt and way-forward line, a blank line, then the reason (`reroute.go`, the `report = fmt.Sprintf(...)` line).
   - The older line needs to be limited to the non-reroute halt.

2. **LOW**, `_lym/landing/summary.md`, "Verify findings" bullet: it was left as it was after the F3 change.
   - It says "a cut that lands inside a line drops that line's start."
   - `logTail` now keeps a byte cut when the log's last line alone spans the window. Its own doc comment says "unless no other line follows it".
   - The bullet states this without the exception. The red-first gate's `logTail` call (`redfirstgate.go:276`) shares the behaviour, and the summary's sentence about it stays correct.

The other `HaltReport` and `logTail` sites agree with the change. The restore halt (`run.go:652`) sets no `HaltReport`, which the review already rejected as a finding.

**Tool calls**
- grep for `StateBlocked, Reason|HaltReport|blockedReason`, plus the `blockedReason` body: my context did not show the full set of halt sites or readers.
- grep for `logTail|RerouteCapWayForward|HaltReport|halt report` across `internal`, `contracts` and `docs`: my context did not show the other `logTail` callers or any outside docs.

I created no throwaway repositories.
