---
round: 2
focus:
  - "In internal/shuttleengine/claudeengine/command.go, check `OpenLaunch` and `writeOpenFiles`: does an opened session whose resolved prompt-cache TTL is under one hour get the subagent gate rule in its appended system prompt, and does one at one hour get none, including the branch where `creelFlagDirForHook` is empty?"
  - "Check that the `doc.go` sentence saying a session on a shorter TTL is told in its subagent passage to keep gate calls out of its subagents and forks is true for every launch path: `Prepare` and `OpenLaunch`."
  - "Check that `docs/overview.md` (the passage on requests outside the main conversation) and the `DarnFragmentMakeChange` doc comment in contracts/stencils/stencils.go agree with the diff: subagent, fork and helper requests take the role's own TTL, and the darn writer's subagents run no gate."
---

The focus names the three places round 1 found out of step with the change.
