# Entry measuring the gate's own cost cannot take its after figures in-run

`gate-cost-post-landing-measure` · Task · enhancement, gate, stencil · running · Code-Burler-Review

Imported from [issue #409](https://github.com/Knatte18/loomyard/issues/409).

An entry whose goal was to measure the cost of a no-test `lym gate test` call before and after a change to `lym gate test` itself could not take its after figures inside the run.
The installed `lym` runs the old gate code, and running a branch build against the live hub would make that build the hub's config writer.
The parent dropped the after measurement mid-run.

This is abnormal because the entry was accepted and shaped without noting that a change to the gate's own code cannot be measured after the change from within the run that makes it.
The Darn/Write stage should flag such an entry, and the entry should plan the after measurement as a step after landing, once the new `lym` is installed.

Suggested fix: add guidance to the entry-writing stage, or a check in it, that an entry measuring the gate's own cost splits the after measurement into a post-landing step.

Provenance: task `gate-call-fixed-cost`, note `Darn-Write.md`.
