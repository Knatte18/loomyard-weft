# Start a sampler session on its brief's first step at once

The sampler agent's prompt ended its `## Start` section by telling the agent to say what it understood and then wait for the operator's message.
Every sampler session so stopped after its first turn, even when the brief named the work and its order in full.

## Change

- `contracts/stencils/sampler/sampler-template-agent.md`: `## Start` now tells the agent to read the brief and start its first step at once, saying in one line what it starts on.
  It asks the operator first only when the brief leaves open which step comes first or how a step is done.
- The same stencil's `## Working` list gains one item: after each committed step the agent shows the operator what it committed and goes on to the next,
  stopping only for a choice the brief leaves open or when the operator stops it.
- `internal/samplerengine/doc.go` describes the agent as starting the brief's first step at once.

Every other line of the stencil, and the session's ending through `lym loom sampler-done`, is unchanged.

## Design decisions

- No test pins the new behaviour: the change is prompt prose alone, and a test of it would pin the stencil's wording, which the repository's tests never do.
  No Go behaviour changes.

## Merge danger

**Door:** two-way
**Blast radius:** sampler
