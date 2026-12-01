# Fixer's never-git-on-_lym rule is not enforced and leaves no way to size the records branch

`fixer-git-on-records-unguarded` · Note · bug, burler, stencil, process

Imported from [issue #351](https://github.com/Knatte18/loomyard/issues/351).

**What happened.**
A code-review fixer ran a read-only `git -C _lym rev-list --count` to size the records branch, and the command ran.
The agent itself reported this as a rule slip.
The fix step's rule (`contracts/stencils/burler/burler-step-fix.md`) says:

> You must never push,
> and you must never run any git command against a `_lym` path

**Why it is abnormal.**
The rule is stated in prompt text, and nothing refused the command.
The note names a need, sizing the records branch, and no sanctioned way to meet it.

**What to do.**
Decide whether read-only git on `_lym` is allowed for a fixer.
If it is, say so in the rule.
If it is not, have the shell guard refuse it, and offer a `lym` verb that reports what a fixer may need to know about the records branch.

Provenance: task `record-history-check-cpu`, note `burler-code-r1.md`.
