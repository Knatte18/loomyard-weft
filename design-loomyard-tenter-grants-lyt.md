# Grant loomyard tented agents its sandbox hubs

`loomyard-tenter-grants-lyt` · Note · enhancement, shuttle

Depends on: [`tent-gate-refused-account-grant`](design-tent-gate-refused-account-grant.md)

## Seen

loomyard owns its sandbox hubs `lyt` (`/home/knatte/Code/lym-test-LYMHUB`), `cs` (`/home/knatte/Code/lym-csharp-LYMHUB`) and `sbone` (`/home/knatte/Code/lym-sandbox-onerepo-LYMHUB`),
listed in loomyard's `creel.sandbox_hubs`.
Its agents should change `lyt`'s code, config and `_tenter/` policy without the operator (operator, 2026-12-13).
Once loomyard turns `shuttle.tenting` on, its agents reach only what loomyard's `_tenter/` policy grants,
so the config and board writes `creel.sandbox_hubs` permits fail inside the tent until the policy grants their paths.

## Idea

loomyard's `_tenter/grants.yaml` grants read and write on the whole `lyt` hub directory, `_bolt/_tenter/` included,
since a changed `lyt` policy still waits for the operator's `lym tenter approve`.
It grants read and write on the Bolt checkouts of `cs` and `sbone`,
and read on the per-user machine record of hubs that `internal/sandboxhub` reads to judge the permit.
The git common dirs of every granted repository keep their `config` and `hooks` read-only, as the agent's own worktree does:
the sandbox's dobby runs git there unconfined, so a planted hook would run on the host.
The operator approves the changed policy with `lym tenter approve`.
