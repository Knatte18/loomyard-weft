# Dobby resumes a run already failed by a beam stop's resumable end

`beam-stop-strand-followup-637556` · Task · enhancement, dobby · draft

Depends on: [`dobby-pass-wave-followup-5af1cb`](design-dobby-pass-wave-followup-5af1cb.md), [`beam-stop-strands-runs`](design-beam-stop-strands-runs.md), [`dobby-runs-in-process`](design-dobby-runs-in-process.md), [`dobby-catchup-board-ahead`](design-dobby-catchup-board-ahead.md)

A run whose loop lym beam stop ended for resumption is re-stepped when the next dobby's pass is the first to find the dead loop.
If a caller outside a Go driver reports the dead loop first, the run is written failed with cause loop-ended-by-lym-for-resume.
The next dobby's pass then skips the run and leaves it halted.
The dobby's pass should pick up a failed run whose stop cause is the resumable lym end and re-step it, as the driver's resume_stop row does.
The run beam-stop-strands-runs accepted this gap as narrower than its goal.

The arbiter of run beam-stop-strands-runs left this work outside the run when it ruled finding F5 of round 1 at Code-Bouncer: Accept the gap and keep the code. A run whose beam-stopped loop was reported failed, by a caller outside a Go driver, before the next dobby's pass stays halted, and the summary's Design decisions bullet records it.
