```yaml
lens: fix-way-forward
outcome: reported
```

Lens fix-way-forward: I checked whether every step, refusal and test row the fix added can be carried out from the state it names and leads somewhere.

- **MEDIUM.** Changed text: D2's linked-but-no-mail bullet ("update lym on both machines, and restart a peer service whose binary predates peer mail") and the matching D2 criterion ("a restart of a peer service whose binary predates peer mail").
  - Summary: the restart step names no command that restarts a running peer service, and `lym peer start` does not restart one.
  - Evidence: `UnitStarts.PeerService` returns `StartOutcome{Running: true}` with no action when the unit is active, and `Running: true, Outside: true` when a service outside the unit holds the lock (`lymnet/farmserve/unitstarts.go`, the `case state.Active` branch and the `!free` branch). A grep for "restart" in `internal/peercli/*.go` and `lymnet/farmserve/unitstarts.go` finds nothing.
  - Consequence: an operator who updates lym and runs `lym peer start` reads "running" while the old binary keeps carrying no mail. The bullet should name how to restart, such as stopping the unit or the process and then running `lym peer start`, or say that no lym verb restarts it.
- **LOW.** Changed text: D2's no-meeting bullet (`lym peer join <machine>` when this machine already approves) and its not-linked bullet (`lym peer join <machine>`, then `lym peer start` here).
  - Summary: these refusal steps leave out that both verbs refuse inside a tent. D4's rewrite says so ("so a tented orch asks the operator to run them"), but D2 does not.
  - Evidence: `internal/peercli/join.go:30-33` and `internal/peercli/start.go:95-97` both refuse with `d.inTent()`.
  - Consequence: a tented orch that reads a D2 refusal runs the verb and is refused. The not-linked bullet's "(D4)" pointer partly covers this; the no-meeting bullet has none.
- **LOW.** Changed text: D4's "when it shows the link not linked or not taking mail, take the step D2 names for that meeting state".
  - Summary: D4 gives `lym peer list` only the `linked` and `mail` fields, so `lym peer list` cannot tell D2's "other side does not approve" state from its "approves but not linked" state.
  - Evidence: D4 says ``lym peer list` gains, per approved peer, the meeting record's `linked` and `mail` state``. D2 picks between bullets on the meeting's other-side approval, which `joinLacks` reports through `lym peer join` (`internal/peercli/join.go:102-103`, "does not approve this machine yet").
  - Consequence: the operator can still pick the step from D4's first check, `lym peer join`, so the way forward exists, but D4 points to the wrong check.

No throwaway repositories were created.

Tool calls:
- One grep of `internal/peercli/*.go` and `lymnet/farmserve/unitstarts.go` for "restart", and of `internal/peercli/list.go` for its fields, to check whether any verb restarts a running peer service. My context held none of `list.go` and no search for a restart path.
