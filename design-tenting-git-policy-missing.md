# A tented task cannot commit on a hub whose host git policy is not approved

`tenting-git-policy-missing` · Task · bug, shuttle, git · draft

## Seen

Found in the third tenter trial (`docs/research/area-trial-sandboxes-round-3.md`).
On `cs` and `sbone` the hub's host git policy directory under `tenter-git/<hub id>` did not exist.
`lym` accepted `shuttle.tenting=true` and started tented writers.
The refusal came only at the first commit, after the writer had done its work,
and the handoff check then re-prompted the writer in a loop.
It held each hub for under two hours.

## What to build

A tented start is refused while the hub's host git policy is missing or not approved,
before any agent session starts.
The refusal is `tenting.HostGitRefusal` or says the same: which directory, and how the operator installs and approves it.

`lym` installs and approves no policy itself; the approval stays the operator's.
