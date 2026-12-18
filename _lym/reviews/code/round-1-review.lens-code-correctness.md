```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness review of the diff in `internal/creelcli/smoke_broker_test.go`.

**Cases run, function by function:**

- **`callerCap` (`smoke_broker_test.go:235`).**
  - Ran with 3 s (`brokerKeepWarmCap`): the key is `keep_warm_cap_roles.caller`, which `keepWarmCapFor` (`claudeengine/command.go:258`) picks over `keep_warm_cap`. `ValidateKeepWarm` accepts 3 s because the floor is stamped to that value (`smoke_broker_test.go:143`).
  - Ran with 30 s: it is below the default prompt-cache lifetime and passes. The key form is the same as `loadedCapFor` (`smoke_broker_hostruns_test.go:175`).
  - Failure path: when `configengine.Set` fails, `setConfig` stops the test with `t.Fatalf`, so no later step runs under a wrong cap. Correct.
  - Resolution: `BrokerDial` reads the cap through `shuttleengines.KeepWarm` with `LYM_STRAND_NAME` when it dials (`creelcli/brokerdial.go:44`). `agentname.Parse` gives role `caller`, and `baseRole` keeps `caller`. So a call reads its cap as it starts, as the doc comment says. Correct.
- **`brokerCallerRole` and its use in `newBrokerHub` (`:69`, `:214`).** The strand role is unchanged (`"caller"`). Correct.
- **Steps 1–3 at the hub default of 3 s.**
  - Step 1's start, step 2's start and step 3's joining start each assert an exit at the cap, so the 3 s default is right for all three.
  - In step 3, `hub.tented` returns before `callerCap(brokerLoadedCap)`, so no caller call runs across the switch.
  - The run is still unfinished when the join runs: the stub sleeps 3600 s, and the runner is killed only in step 4.
  - The join's output is now checked against `run.ID` after the listing (`:746`), with the same assertion and message as before. Correct.
- **Steps 4–9 at 30 s.**
  - Step 4's join of a dead run ends on the "ended with no recorded result" answer, not at the cap.
  - Step 5's loom step expects exit 1 and `"ok":false`. With 30 s its join can wait for the recorded failed result, which yields the same envelope. Its result read is still polled.
  - Steps 6–9 (replay, end, list, post --parent) end on the host's answer.
  - Step 7's intruder is a prime strand with its own role. It spoofs `LYM_STRAND_NAME` and resolves the caller's 30 s cap, but its refusals answer at once.
  - Correct.
- **Step 10 (`:900`–`:902`).**
  - 3 s, then the start, then 30 s: the start must exit at its cap.
  - An early `t.Fatalf` between the two `callerCap` calls (in `wait`, or a failed `Set`) ends the whole test function, and no later step or subtest runs. So no state is left wrong for a later reader.
  - The later listing polls, the reed list, status and remove calls (the original failure) and the attach refusal all run at 30 s. Correct.
- **Subtests.** They drive their own strands (`s.pane`, `smoke_broker_hostruns_test.go:131`), not the caller's pane, so the caller's 30 s cap does not change them. Correct.
- **`brokerCallWindow`.** It is 3×30 s + 30 s = 120 s. Every caller call now waits at most one 30 s cap, or a 3 s cap that is waited out, plus its answers, and stays inside the window. Correct.

**Not a finding:** the starts that run at 3 s (steps 1–3 and 10) still need their first broker answer within 3 s. That residual exposure is the one the parent's decision accepts ("drops to 3 s only around the starts that assert a call ends at its cap").

**Findings:** none.

**Tool calls:**
1. Searched for the readers of `KeepWarmCaps` and `KeepWarm`, to learn where a tented call reads its cap. The manifest held only the config side.
2. Read `internal/shuttleengines/keepwarm.go:25-90` and searched for its callers, to confirm how the caller strand's role is resolved and that `BrokerDial` reads the cap when it dials.

No throwaway repositories were created.
