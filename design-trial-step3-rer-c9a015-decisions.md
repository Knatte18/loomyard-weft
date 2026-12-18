# Decide what follows the second rerun of tenter trial step 3

`trial-step3-rer-c9a015-decisions` · Note · feature

Depends on: [`trial-step3-rer-1b9c97-decisions`](design-trial-step3-rer-1b9c97-decisions.md)

Report: `docs/research/trial-step3-rer-1b9c97-decisions.md`.

Findings that ask for a decision:

- No .NET test runs inside a tent: the shipped policy denies the loopback bind vstest needs (filed as `tent-local-tcp-blocks-vstest`).
- A tented session overruns the `session_bytes` budget, as the `cs` orch reported (filed as `tent-session-bytes-overrun`).
- Step 3 is still owed on `cs`, whose tenting is off and whose cancelled run keeps its pair: whether to rerun it once the tent lets the test host bind.
- `sbone` and `lyt` are left with tenting on: whether they stay so.