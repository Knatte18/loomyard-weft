# Warn Claude agents that Edit can drop a trailing space

An agent reported that the Claude harness's Edit tool dropped the trailing space of a `new_string`,
joining it to the next token, while the edit still reported success.
The file then held text the agent did not send, and agents here are required to change files with Edit or Write.

The Claude copy of the edit directive now tells agents never to end an Edit's `old_string` or `new_string` on a space,
and to end both on the token that follows.
This works around the fault in the prompt; the Edit tool is not part of this repository.

The Codex copy does not get the rule, because the fault is in the Claude engine's own tool.
The package doc of `internal/editdirective` and `pattern/PATTERN-stencil-ownership.md` now allow this:
a rule that works around a fault of one engine's edit tool stands in that engine's copy alone,
as an exception to every copy carrying every rule.

Closes #554

## Merge danger

**Door:** two-way
**Blast radius:** stencils
