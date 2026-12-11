```yaml
lens: fix-way-forward
outcome: reported
```

Lens: fix-way-forward. I checked that each refusal, way forward, join path and criterion row the fix added can be reached from the state it names and leads to progress.

1. **MEDIUM.** D5/D6 changed text: "a gated kind's caller joins its own brokered run by its id" and "Once its keep-warm cap passes it exits naming the run, which a later call joins by its id."
   - **Summary:** the join-by-id way forward is now extended to gated kinds, and their callers have no way to join by id.
   - **Evidence:**
     - Loom's driver re-runs the step with fixed argv: `RunUntilStop(ctx, c.spec, []string{"loom", "step"}, attempt, …)` (`internal/loomcli/drivewiring.go:422`).
     - That argv carries no run id. So once a `loom-step` caller passes its cap and exits, the loop's next call sends a fresh `start` of the kind rather than joining the runner that still holds the step.
     - D5 says only that "a gated kind's code runs its own probes as it does in-process". Nothing names how a second `loom-step` start, or a second `webster` start, for the same target finds the first runner. Nothing says whether it is refused while that runner lives.
     - The webster run, the step's longest kind, spans hours, so the cap is passed in normal use.

2. **MEDIUM.** D5 changed text: "takes it as finished only once `list` answers its recorded result".
   - **Summary:** no way forward is named for a host runner that dies before it records a result.
   - **Evidence:**
     - The runner is the only writer of the result record in the broker run directory.
     - `list` answers strand liveness but no runner liveness (D3's `list` bullet).
     - A runner killed by a reboot or a crash, or one whose record write fails, therefore leaves every tented join, and every later join by id, waiting with no end state.
     - The attach path this replaces still harvested a finished run from its files when reed's bookkeeping failed (`internal/shuttleengine/attach.go:129-158`).
     - The fix names neither a dead-runner answer in `list` nor a way forward for this case.

3. **LOW.** D3 Bound changed text: "a cleared `Held` refuses a relaunch of the run's own strands … The way forward for either is the host shell."
   - **Summary:** the way forward names no step.
   - **Evidence:** the hold is set only by `EndStrandProcess` (`internal/reedengine/hold.go:29`), and the relaunch refuses without it (`internal/reedengine/hold.go:108-110`). "The host shell" does not say which verb re-holds or relaunches the strand, so a reader cannot carry it out as written.

4. **LOW.** D7 criterion changed text: "a replayed line under a policy granting D2's identity directory is refused".
   - **Summary:** the row does not name the access, and D7 refuses only a write or redirect over the identity directory.
   - **Evidence:** D7 guards that directory as a path a tent "must not write or redirect", and the sibling row says "a policy with a write grant over D2's identity directory". A read-only grant would start, so the row as worded can describe a state D7 does not refuse.

5. **LOW.** D7 changed text: the revival check start now passes the guarded paths, which include D2's identity directory and D5's broker run directory under the per-user lym state directory.
   - **Summary:** the Open risks section is stale.
   - **Evidence:** the risk line names only a policy granting a tmux socket directory as refusing "every replay at the next reed start". A policy whose write grant reaches the per-user lym state directory now refuses every replay as well, and that line does not name it.

I created no throwaway repositories.

Further tool calls:
- One `Bash` call read `internal/loomcli/cli.go:100-110` and grepped `RunUntilStop`, to confirm how loom's step subprocess is driven and timed out. My context held only the call site.
