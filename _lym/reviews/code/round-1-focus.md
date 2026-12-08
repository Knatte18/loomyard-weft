---
round: 1
focus:
  - "internal/landingshed/finalize_join.go gateWatched: a stop counts only when the gate returned an error. Settle what gate.checkResult (and the verify it runs) returns when its context is cancelled mid-run: if a killed gate can come back as a failing Result with a nil error, the stop is dropped and the leader goes on to the fixer or bisection with a verdict from a cancelled gate."
  - "internal/landingshed/finalize.go landUnderLock loop: `retried = true` moved from the loop header into the merge-in-required branch. Check every other `continue` in that loop, and the new join.joined branch, for a path that can now spin without bound or retry the merge-in more than once."
  - "Join restart path: after a stopped lone gate (gateAndFix returning nil) or a stopped chain gate (leadBatch returning false), settle whether state written before the gate is left consistent for the retake: the fixer attempts record, the members' queue entries or outcomes takeBatch wrote, the chain commit, the detached worktree, and fz.join.watch left set when checkGate's pre-verified early return skips gateWatched."
  - "Joining-run side (finalize_preverify.go leftToLeader / leaderTakesRun): a run skips its pre-verify on a mark whose TakesUntil is still ahead. Check the order of the joining run's queue entry write against that read and the leader's last poll at TakesUntil, and whether gating under the lock afterwards is the only cost when it misses, as the change description's Bound claims."
  - "Production wiring: watching requires fz.deps.Gather.Sleep and Gather.Now. Confirm the real Finalize deps set them, and that the mark's PID/StartTime from Lock.Owner() name the leader's live process, so the feature is not inert outside tests."
  - "Board entry is a defect report (wasted second gate); check whether a commit of the range carries the Root-Cause: trailer the rubric asks for when the record asks to fix a bug."
  - "Merge danger two-way: the diff adds a file to the landing queue directory and a config key. Check whether an older binary's config loader or queue reader rejects either, and whether the blast radius `landing` covers what the diff can break."
  - "Docs and comments against code: pattern/PATTERN-daemon-wakeups.md says the watch reads the queue while the gate runs, the code reads only until TakesUntil; check this and the other changed prose (overview, role-landing-halts, template.yaml, doc.go) for claims the code does not bear out."
---

Seed focus on the cancellation contract of the watched gate, the reworked retry loop, and state left over between a stopped gate and the retaken batch, where a defect would land wrong code or corrupt run state.
