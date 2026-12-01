# Code-review fixer cannot take a measurement a finding asks for at the merge base

`fixer-no-merge-base-measure` · Note · bug, burler, stencil

Imported from [issue #350](https://github.com/Knatte18/loomyard/issues/350).

**What happened.**
In a code-review round, a finding asked the fixer for a measurement taken at the merge base.
A fixer may make no second checkout, so it could not build the merge-base binary.
The figure was taken only because the installed `lym` happened to match the merge base in the sources of the measured verb.

**Why it is abnormal.**
A review can raise a finding that the fixer has no sanctioned way to satisfy.
Whether it can be answered then depends on which `lym` build is installed on the machine.

**What to do.**
Either give the round a sanctioned way to obtain a merge-base build or baseline figure,
or tell reviewers not to raise findings that need one, and tell the fixer how to record such a finding.

Provenance: task `record-history-check-cpu`, note `burler-code-r1.md`.
