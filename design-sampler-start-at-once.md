# Start a sampler session on the first step of its brief instead of waiting for the operator

`sampler-start-at-once` · Task · bug, stencil, loom · starting · Worktree-Create

## What was seen

Every sampler session stops after its first turn.
The `## Start` section of `contracts/stencils/sampler/sampler-template-agent.md` tells the agent to read the decision record,
say in a line or two what it understood, then wait for the operator's message.
On `gui-sketches` the brief named the work and its order in full, the agent restated it and proposed its first step,
and then sat idle until the orch told it to go on.
The operator wants a sampler to start the work its brief sets out at once.

## Change

- The `## Start` section tells the agent to read the decision record and start its first step at once,
  saying in a line what it starts on.
  It asks the operator first only when the brief leaves open which step comes first or how a step is done,
  a choice the brief does not settle.
- Through the session, the agent goes on to the next step after each committed one,
  showing the operator what it committed, and stops only for a choice the brief leaves open or when the operator stops it.
- Any other line of the stencil, and the sampler's ending through `lym loom sampler-done`, stays as it is.
- Update any test or doc that quotes the old start text.
