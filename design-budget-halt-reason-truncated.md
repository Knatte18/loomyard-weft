# Verify-budget halt reason cuts off the finding and carries a stranded second way forward

`budget-halt-reason-truncated` · Note · bug, gate, darn

Imported from [issue #562](https://github.com/Knatte18/loomyard/issues/562).

The reason of a Darn-Write halt on budget findings is hard to act on, in two ways.
Both showed in halts of two separate runs.

1. The budget finding in the reason's opening is cut off with `...`, in the middle of the figures or of a word:

   > CPU seconds 25.1, 1.6 past the 23.5 a baseline of 15.0 allows, the CPU allowance holding 1s of slack for.... No rerun or fixer mends it, so the run stops here

   > processes 432, 9.6 past the 422.4 a baseline of 352 allows, git calls 432, 9.6 past the 422.4 a baselin.... No rerun or fixer mends it

   The same reason then says "each package's budget finding line in the output names what rose".

2. The reason ends with a second way-forward clause, stranded on its own line behind a leading semicolon after the gate output's own way forward:

   > ...or, for a cost or a test count the change must raise, state why with lym gate baseline raise &lt;package&gt; --reason &lt;why&gt;
   > ; way forward: run "lym loom resume" in the task worktree, which re-spawns Darn-Write with a fresh verify budget

A reader gets truncated figures and several way-forward clauses, and has to work out which one to follow.

What to do: keep each budget finding whole in the reason, or cut it at a clause boundary and name the log that holds the rest;
give the reason one way forward.

Provenance: run-note-default-project/loom-halt.md, weave-batch-gate-parent-merge/loom-halt.md
