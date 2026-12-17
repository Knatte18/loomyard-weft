# Report the third trial of confined agents on the three sandbox hubs

Adds `docs/research/area-trial-sandboxes-round-3.md` and its entry in `docs/research/README.md`, both open, with no code change.
The report follows the plan of the two earlier trials and runs it on `lyt`, `cs` and `sbone` with confinement switched on.

What the trial found:

- On the Go hub `lyt`, pausing and resuming a run held, and a restart of the hub brought its session back unconfined and picked the run up again;
  the second trial's refused start at a restart did not recur.
  One run with confinement on took 6 min 36 s against 5 min 18 s off; one run each, load not recorded, spend not measured.
  A landing with its deploy under confinement was not shown.
- On the C# hub `cs` and the one-repository hub `sbone`, no confined writer could commit
  until the operator approved the hub's host git policy, which does not exist until installed.
  The refusal came only at the first commit, after the writer's work, and cost over ten hours.
  After approval, `cs`'s writer committed and its verification then stalled behind a blocked fixer session; `sbone`'s writer stayed uncommitted.
- On `sbone`, the confined agent's own file shows the closed-means-closed attempts refused and the worktree write allowed.
- On `cs`, a confined drift capture started only after 57 s and then failed with `The build failed`, since the shipped agent policy grants no NuGet cache.

Steps 4 and 5 on `cs` and step 5 on `sbone` did not run.
The report lists five findings that ask for a decision; confinement stays on in all three hubs.

## Design decisions

- `cs` and `sbone` steps that did not finish are reported as unfinished, not red, on the word of the hub's orchestrator;
  the switch was left on in both, and the report says a reader who counts the commit refusal as red should turn it off.
- A task's profile could not be set from the trial's writer, so every trial run used the default profile.
- The slip of one `cd` is named in the report; later calls used absolute paths.

## Merge danger

**Door:** two-way
**Blast radius:** docs
