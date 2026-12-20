# Finalize escalates a landing gate that never ran as a missing decision

`finalize-unrun-gate-escalation` · Task · bug, landing, gate, farm · draft

Depends on: [`farm-gate-drops-update-files`](design-farm-gate-drops-update-files.md), [`stale-branch-baseline-halt`](design-stale-branch-baseline-halt.md), [`cold-restore-bytes-in-lym`](design-cold-restore-bytes-in-lym.md), [`farm-refuses-during-deploy-gap`](design-farm-refuses-during-deploy-gap.md), [`lym-long-lived-heap-cut`](design-lym-long-lived-heap-cut.md), [`farm-ram-root-from-memory`](design-farm-ram-root-from-memory.md), [`merge-in-landing-old-commit`](design-merge-in-landing-old-commit.md), [`gate-test-output-hint`](design-gate-test-output-hint.md), [`landing-batch-keeps-place`](design-landing-batch-keeps-place.md), [`test-fold-verifytree`](design-test-fold-verifytree.md)

Imported from [issue #521](https://github.com/Knatte18/loomyard/issues/521).

## What happened

A run halted `blocked` at Finalize (`escalation-to-human`) because the landing gate never ran.
The farm ran another lym build than the hub, and no peer could take the tier.
From the halt note:

> landing escalate: the fixer of Finalize found a fix that needs a decision the decision record does not make
> [...] No test failed and nothing compiled wrong, so there is nothing to fix on the task branch; I made no commit. The landing gate never ran: its log ends with the call's host as farm and no listed peer able to take tier2.
> [...] `lym gate status` still reports the same, with the farm `up: false`.

The way forward printed with the halt says to record a decision or to "settle the conflict on the task branch so the record's decisions hold".

## Why it is abnormal

- An unavailable gate host is an infrastructure fault, yet it reached a landing fixer as if the task branch had to be fixed.
- It surfaced as a missing decision, and the way forward talks about a conflict on the branch that does not exist.
- The run stopped although the gate might have run on the hub's own machine.

## What to do

Have Finalize tell "the gate did not run" apart from "the gate failed", and spawn no fixer for the former.
Halt with a way forward that names the real remedy (install the hub's build on the farm, or allow a local run), or fall back to a local run where the run's decisions allow it.

Provenance: test-fold-ideengine/loom-halt.md
