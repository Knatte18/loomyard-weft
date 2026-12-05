# A gate pass recorded by tree hash spares a repeat run of the same gate

`gate-pass-reuse` · Task · enhancement, gate, landing · draft

Depends on: [`rename-jacquard-to-arras`](design-rename-jacquard-to-arras.md), [`farm-ssh-without-root`](design-farm-ssh-without-root.md)

## Seen (operator, 2026-12-05)

A run often runs the same gate twice on the same code.
GitHub issue #401 is one case: a beam's landing runs the parent's finalize gate on a tree that its last member's landing had just passed.
The operator knows of several such repeats.
On a hub whose gates take half an hour, as the Models hub on OSL-1046, each repeat costs that half hour.

## Idea

A gate pass is recorded against the tree hash it tested, the gate key and the tiers it ran.
Before any row runs a gate, it looks for a pass of the same tree, key and tiers and records that pass in place of a new run.
Any change of the tree, such as a parent commit the beam lacks, or any change of the tiers still runs the gate.

The task first lists every place in darn, jacquard and a beam's landing that runs a gate:
the writer's own run, Code-Review's fixer, Parent-Align, Finalize and the beam landing.
For each place it states whether the tree can equal one already gated, and the reuse covers each such place.
