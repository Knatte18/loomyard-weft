# Code-review finding class design has no hand-off to the parent except deferral

`design-finding-no-parent-handoff` · Note · bug, burler, shed

Imported from [issue #483](https://github.com/Knatte18/loomyard/issues/483).

A code-review fixer received a finding it could not resolve in a fix round and found no way to pass it to the parent.

Evidence, quoted from the agent's friction note:

> F1 asked for a port of a reference's hoisting limit as if it were a change at the string top, but the reference's limit lives in two extra cells of its banded solve and a PID-driven motor, which Models' chain has none of; no fix round can build that, and the finding class `design` gave no way to hand it to the parent but deferral.

This is abnormal: a finding that is valid but outside what a fix round can build (a design-class finding whose premise does not hold, or whose fix is a redesign) has only deferral as an outcome.
The parent never sees it as a question to decide, so it is closed without a ruling.

What to do: give the fixer an outcome for a design-class finding it cannot fix, such as an escalate-to-parent disposition that posts the finding and its reason to the parent and records the parent's ruling.

Provenance: td-bit-rotation-swing-decisions/burler-code-r1.md