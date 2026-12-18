# Finalize re-halts at the parent lock after each goto/resume the halt note prescribes

`finalize-parent-lock-rehalt-loop` · Task · bug, landing, tender, loom · draft

Depends on: [`gates-skip-guards-and-new-tests`](design-gates-skip-guards-and-new-tests.md), [`weave-batch-skew-misclassed`](design-weave-batch-skew-misclassed.md), [`answerer-swallows-operator-step`](design-answerer-swallows-operator-step.md), [`landing-cpu-baseline-noise-stops`](design-landing-cpu-baseline-noise-stops.md), [`planparser-exten-followup-8869ec`](design-planparser-exten-followup-8869ec.md), [`circling-continue-ignores-grant`](design-circling-continue-ignores-grant.md)

Imported from [issue #500](https://github.com/Knatte18/loomyard/issues/500).

What happened: a run at Finalize halted four times in a row while waiting for the parent lock on `main` held by another run.
Every halt note carries the same way forward, and following it produced the next identical halt:
`halted while waiting for the parent lock on "main" held by scoper-none-silent-nested-module, as "lym loom pause --after Finalize" asked; way forward: run "lym loom goto --to Finalize", then "lym loom resume"`
History shows the loop: `Finalize / stuck` (repeats 1), then `Finalize / goto`, `Finalize / stuck`, `Finalize / goto`, `Finalize / stuck`, `Finalize / goto`, `Finalize / stuck`; each goto-resume pair ended 7 to 30 seconds later in the same halt.

Why abnormal: the halt is attributed to "lym loom pause --after Finalize", and the prescribed goto + resume does not clear that pause or wait for the lock, so the way forward cannot succeed while the lock is held. The halt is also anomaly `escalation-to-human` for a transient wait on another run.

What to do:
- Make the pause-after-Finalize wait on the parent lock block until the lock frees, or clear the pause when goto re-enters the row.
- Make the halt note name the lock holder's expected release, or a verb that waits on it, instead of a goto that re-halts at once.

Provenance: hubforge-batten-beam-board-fab/loom-halt-2.md, hubforge-batten-beam-board-fab/loom-halt-3.md, hubforge-batten-beam-board-fab/loom-halt-4.md, hubforge-batten-beam-board-fab/loom-halt-5.md