# Tell agents never to end an Edit string on a space

Claude's Edit tool can drop a trailing space of `new_string`, such as in `for ` or `:= range `.
The text is then joined to the next token, and the edit still reports success.
The Claude copy of the file-editing directive now tells every spawned role to end `old_string` and `new_string` on the token that follows, never on a space.

Closes #554

## Design decisions

- The line stands in the Claude copy alone.
  The fault was reported for Claude's Edit tool, and the Codex copy tells its agents to edit with `apply_patch`.
- The package doc of `internal/editdirective` and `pattern/PATTERN-stencil-ownership.md` said that each engine's copy carries every rule.
  Both now say that a rule working around a fault of one engine's own edit tool stands in that engine's copy alone.
- No test is added: the change is instruction text, and its wording is judged by reading it.

## Merge danger

**Door:** two-way
**Blast radius:** stencils
