# Build tenter into the lym binary, used only around agent launch

`tenter-in-lym-binary` · Note · enhancement, shuttle, cli

Depends on: [`tenter-wraps-each-agent`](design-tenter-wraps-each-agent.md)

Today tenter is a standalone binary, and lym starts it around each agent session it spawns.

Idea: build tenter into the lym binary, used only around agent launch, as `lym tenter run <agent> ...`.
The rest of lym never runs inside tenter.

- Dispatch `tenter run` before cobra parses lym's root flags.
- Lym's package initialisers run in the short wrapper process before the restriction.
  Go opens files close-on-exec, so nothing should carry into the agent;
  a test checks that no open file or environment variable of lym's reaches the agent.
- One binary needs no separate install and no version match between lym and tenter.
