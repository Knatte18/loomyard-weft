# Edit drops a trailing space of new_string: note it in the file-editing directive

`edit-trailing-space` · Task · enhancement, stencil · running · Code-Burler-Review

Imported from [issue #554](https://github.com/Knatte18/loomyard/issues/554).

## What happened

A code review fixer reported:

> Edit dropped the trailing space of a `new_string` that ended in one, such as `for ` or `:= range `, and joined it to the next token.
> This broke the deliberate red-check break twice, once as a build failure on the farm and once as a leftover diff after the restore.
> An `old_string` and `new_string` that end on the following token avoid it.

## Why it is abnormal

The file gets text the agent did not send, and the edit reports success.
The behavior is that of the agent harness's Edit tool, not of lym code.
It reaches lym agents because lym requires them to change files with Edit or Write.

## What to do

Consider one line in the file-editing directive: end an Edit's `old_string` and `new_string` on a non-space token.

Provenance: cut-gatecli-tests/burler-code-r1.md
