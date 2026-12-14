Fixed `TestStencils_NoUnboundedAskOperator` (`contracts/stencils`, stencil `sampler-template-agent`).

The Start section's ask-first sentence now reads "Do not ask the operator first unless the brief leaves open which step comes first or how a step is done."
The meaning and the recorded decision are unchanged, and no test changed.
Committed and pushed as `8f4b8e756`.

`lym gate test ./contracts/stencils` and `lym gate test --gate darn-write` pass.
Nothing is left unfixed.
