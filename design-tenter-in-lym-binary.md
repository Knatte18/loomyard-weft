# Build tenter into the lym binary, used only around agent launch

`tenter-in-lym-binary` · Task · enhancement, shuttle, cli

Depends on: [`tenter-config-di-followup-606710`](design-tenter-config-di-followup-606710.md), [`reed-replay-rewrap`](design-reed-replay-rewrap.md), [`ts-worktree-no-node-modules`](design-ts-worktree-no-node-modules.md), [`tent-policy-prob-followup-5959d9`](design-tent-policy-prob-followup-5959d9.md), [`reed-replay-rewr-followup-f23a98`](design-reed-replay-rewr-followup-f23a98.md)

Today tenter is a standalone binary, and lym starts it around each agent session it spawns.

Idea: build tenter into the lym binary, used only around agent launch, as `lym tenter run <agent> ...`.
The rest of lym never runs inside tenter.

- Dispatch `tenter run` before cobra parses lym's root flags.
- Lym's package initialisers run in the short wrapper process before the restriction.
  Go opens files close-on-exec, so nothing should carry into the agent;
  a test checks that no open file or environment variable of lym's reaches the agent.
- One binary needs no separate install and no version match between lym and tenter.
