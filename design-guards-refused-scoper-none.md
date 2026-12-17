# Fix-scope rules ask for lym gate test --guards, which is refused while gate.scoper is none

`guards-refused-scoper-none` · Note · bug, gate, burler

Imported from [issue #482](https://github.com/Knatte18/loomyard/issues/482).

A code-review fix round reported that the guard run its fix-scope rules require is refused.

Evidence, quoted from the agent's friction note:

> `lym gate test --guards` is refused while `gate.scoper` is `none`, which the fix-scope rules ask every round to use.

This is abnormal: the instructions given to a fixer name a verb form that the same configuration refuses, so every round in such a repository hits the refusal and has to work out a substitute.

What to do: make the fix-scope rules and the fixer brief agree with the gate config.
Either omit the `--guards` instruction when `gate.scoper` is `none`, or let `--guards` run with a documented fallback scope.

Provenance: td-bit-rotation-swing-decisions/burler-code-r1.md