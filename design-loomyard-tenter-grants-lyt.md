# Let a tented agent drive its sandbox hubs through lym verbs

`loomyard-tenter-grants-lyt` · Task · enhancement, shuttle · starting · Worktree-Create

Depends on: [`tender-sandbox-hub-reach`](design-tender-sandbox-hub-reach.md)

## Seen

A hub names the hubs of the machine it owns as sandboxes in its `creel.sandbox_hubs`,
and `internal/sandboxhub` lets that hub's run sessions write their hub-wide config and create tasks on their boards.
loomyard owns `lyt`, `cs` and `sbone` this way, and other hubs of the operator's will own sandboxes too.
Once the owning hub turns `shuttle.tenting` on, its agents reach only what the tent grants,
so they cannot drive runs on their sandboxes.
Granting them the sandbox's files would open the tent:
the sandbox's orch, dobby, gate, IDE and direnv run outside any tent,
and would run what an agent wrote there, such as a command-valued config key, a Claude hook, a build file or a launcher.

## Idea

A tented agent drives its hub's sandbox hubs as an operator would, through `lym` verbs alone, for every hub with sandboxes.
It gets no filesystem grant on a sandbox.
The broker runs each verb the agent names against a sandbox hub on the host,
after checking that the agent's hub lists the target in `creel.sandbox_hubs`, as `internal/sandboxhub` judges today.
The verbs cover what driving a sandbox needs, such as board writes, config writes, starting and resuming runs,
`lym tender pause`, `resume` and `revive`, `lym drift defer`, and the reads of status and records.
A config write that sets a key whose value lym runs as a command or a program path is refused,
as is a write of the sandbox's `creel.yaml`, as `internal/sandboxhub` refuses today.
Code in a sandbox changes only through tasks on its own board, run by the sandbox's own agents under its own tent.
A sandbox's `_tenter/` policy changes only through the operator's `lym tenter approve`.
The verbs the broker admits, and the keys it refuses, are settled in Discussion.
