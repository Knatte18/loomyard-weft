# Revive a driver strand that appears after a none revived marker in a quiet halt

`dobby-pass-wave-followup-ea1338` · Note · enhancement, dobby, batten

HaltQuiet treats a `none` revived marker as a spent revive. Suppose a driver strand appears later in the same halt and then dies. Its once-per-episode revive then waits for a status write or a due binary re-step, and for a hand-back halt that never comes. A fix would have HaltQuiet treat `none` as spent only while the child's recorded driver-strand state still shows no strand, read from a file. It is not yet verified that battenshed can reach that record without a process, because the strand reading is the DriverStrand seam wired in battencli. The arbiter's ruling on F4 in run dobby-pass-wave-followup-5af1cb accepted the delay and left this work out of the run.

The arbiter of run dobby-pass-wave-followup-5af1cb left this work outside the run when it ruled finding F4 of round 1 at Code-Bouncer: Accept the delay. The next round's fixer narrows the change description's design bullet that begins `A halted child whose driver strand is live has an unspent revive` so it holds only for a strand present when the pass first saw the halt, and says that a strand appearing after a `none` revived marker is revived only at the next status write or due re-step, which never comes for a hand-back halt. No code change.
