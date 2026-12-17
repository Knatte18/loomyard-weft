# Report the third trial of confined agents on the three sandbox hubs

Adds `docs/research/area-trial-sandboxes-round-3.md` and its entry in `docs/research/README.md`, with no code change.
The trial reruns the plan of the two earlier ones on `lyt`, `cs` and `sbone`,
to check whether confinement (`shuttle.tenting`) is ready to be turned on for real hubs.
The study is left open.

What the trial found:

- On the Go hub `lyt`, pausing and resuming a run worked,
  and a hub restart brought its session back unconfined and picked the run up again.
  The second trial's refused start at a restart did not recur.
- One run on `lyt` took 6 min 36 s with confinement on and 5 min 18 s with it off.
  That is one run each, with machine load not recorded and token spend not measured.
- A landing with its deploy under confinement was not run, since the setting was cleared before the landing read it.
- On the C# hub `cs` and the one-repository hub `sbone`, no confined writer could commit
  while the hub's host git policy was neither installed nor approved.
  The refusal came only at the first commit, after the writer had done its work.
- After the approval, `cs`'s writer committed and verification then failed on the confined .NET build.
- After the approval, `sbone`'s commit was still refused, on a layer reported missing, for a reason not established.
  The writer's question to its orchestrator stayed unanswered
  while the orchestrator waited for the operator's choice on the hub's missing test tier.
- On `sbone`, the confined agent's own account shows its listing and file-creation attempts outside the worktree refused,
  while a write in the worktree and a post to its own orchestrator were allowed.
  A post to another hub's orchestrator was not tried.
- On `cs`, a confined drift capture started on a later round after 57 s and then failed with `The build failed`.
  The hub's orchestrator read the cause as the shipped agent policy granting no NuGet cache, which is not proven.

The report ends with the findings that ask for a decision and what was not run or not shown.

## Design decisions

- The two-runs step is reported red on `cs` and `sbone`, so `shuttle.tenting` was turned off in both.
  It is on in `lyt` only.
- Every trial task ran on the default profile, since the trial's writer could not set one.

## To check by hand

- The `cs` verification account, under `### Two runs: red at the commit and at the gate` in the report
  and in its finding on stuck writers:
  the build finished red rather than stalling,
  and the fixer's session ran its own check before the hibernation and stopped on an expired login after it.
- The `sbone` writer's unanswered question, under `### Run 2` in the report:
  the reason given for the silence, and that the trial writer neither settled the open choice nor asked about it.
- `shuttle.tenting` reads false in `cs` and `sbone` and true in `lyt`, as the report's `## Setup` states.
  These are hub settings outside this repository, so the diff does not show them.
- The tenting-off half of the way-out step was not run on `cs` or `sbone`,
  and the later steps the report lists under `## Not run or not shown` did not run either.

## Merge danger

**Door:** two-way
**Blast radius:** docs
