# Grant a tented hub's agents its sandbox hubs from creel.sandbox_hubs

`loomyard-tenter-grants-lyt` · Note · enhancement, shuttle

## Seen

A hub names the hubs of the machine it owns as sandboxes in its `creel.sandbox_hubs`,
and `internal/sandboxhub` lets that hub's run sessions write their hub-wide config and create tasks on their boards.
loomyard owns `lyt`, `cs` and `sbone` this way, and other hubs of the operator's will own sandboxes too.
Once the owning hub turns `shuttle.tenting` on, its agents reach only what the tent grants,
so the writes the permit allows fail inside the tent, and the agents cannot drive runs on their sandboxes.

## Idea

lym grants a tented agent its hub's sandbox hubs itself, for every hub, from `creel.sandbox_hubs`:
no hub hand-writes these paths into its own `_tenter/` policy.
The tent grants read and write on each listed sandbox hub's directory,
and read on the per-user machine record of hubs that `internal/sandboxhub` reads to judge the permit.
A sandbox's own `_tenter/` stays writable, since a changed sandbox policy still waits for the operator's `lym tenter approve`.
The git common dirs of every granted repository keep their `config` and `hooks` read-only, as the agent's own worktree does:
the sandbox's dobby runs git there unconfined, so a planted hook would run on the host.
The hub's own repository and every hub not listed stay as the tent grants them now.
The grants follow the list: a hub taken off `creel.sandbox_hubs` is no longer granted at the next start.
