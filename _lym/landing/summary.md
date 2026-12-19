# Research: rerun tenter trial step 3 on cs with local TCP allowed

A new report, `docs/research/trial-step3-rer-c9a015-decisions.md`, records the third rerun of step 3 of the tenter trial on the C# sandbox hub `cs`.
The second rerun found that no .NET test ran in a tent, since the agent policy denied the loopback bind vstest needs.
With `network.local_tcp: allow` in the hub's approved policy, `cs` is green:
no tented start was refused, every .NET test call ran inside the tent and passed,
and the change landed on the hub as `a751c9b`.

The report gives the run's steps, its tented test calls with their counts and times,
the `session_bytes` overruns logged in the run's window, and the host load read every 20 seconds through the run.
The second rerun's report and the research index now say that the tent allows local TCP and that `cs` is green.

## Design decisions

- The fix that allows local TCP had landed and was deployed, but `cs`'s approved `_bolt/_tenter/grants.yaml` still said `deny`,
  and a tented start reads that file.
  The run was held until the hub's policy was set to `allow` in `cs`, `lyt` and `sbone` and the operator approved each change.
  The report lists the lag between a shipped policy change and a hub's approved file as a finding that asks for a decision.
- The old cancelled task's pair could not be removed from inside the run.
  The new task took the slug `cs-quantity-is-negative`, with the old task's title and body, so the old pair could not collide with it.
  The hub's orch removed the old pair.
- Step 5, turning tenting off after a failure, did not apply: `cs` keeps tenting on.
- The second rerun's report keeps `status: open`: its `session_bytes` finding and the call on leaving `sbone` and `lyt` tented are still open.

## Check by hand

- The `session_bytes` events in the shared tenter event log name no hub, so the report does not say which came from `cs`.

## Merge danger

**Door:** two-way
**Blast radius:** docs
