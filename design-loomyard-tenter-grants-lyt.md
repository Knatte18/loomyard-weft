# Grant loomyard's tented agents the whole lyt hub

`loomyard-tenter-grants-lyt` · Note · enhancement, shuttle

Depends on: [`area-trial-lyt`](design-area-trial-lyt.md)

## Seen

loomyard owns its sandbox hub `lyt` (`/home/knatte/Code/lym-test-LYMHUB`), and its agents should change `lyt`'s code, config and `_tenter/` policy without the operator (operator, 2026-12-13).
Once loomyard turns `shuttle.tenting` on, its agents reach only what loomyard's `_tenter/` policy grants.

## Idea

loomyard's `_tenter/grants.yaml` grants read and write on the whole `lyt` hub directory, `_bolt/_tenter/` included,
since a changed `lyt` policy still waits for the operator's `lym tenter approve`.
The git common dirs of `lyt`'s repositories keep their `config` and `hooks` read-only, as the agent's own worktree does:
`lyt`'s dobby runs git there unconfined, so a planted hook would run on the host.
