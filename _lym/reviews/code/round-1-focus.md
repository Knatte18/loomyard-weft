---
round: 1
focus:
  - "internal/shuttleengine/run.go launch: walk every point a kill can land between AddStrand and recordStartFinished, including before the first record write. Does each leave something CutOffStarts finds, as the record's Expected section asks?"
  - "internal/shuttleengine/run.go launch and cutoffstart.go: for a launch with an empty PromptLine, and for a kill after the prompt line went out but before the mark was cleared, does the session already have its task while the record still reads pending? What does the dobby then do to it, and is the line it posts true?"
  - "Callers of launch and of the other paths that open a session and send its task later (resume, relaunch, attach, any start outside Runner.launch): does each set and clear StartPending and hold the start lock correctly? Does any leave a running agent reading as cut off, or a cut-off one unmarked?"
  - "internal/dobbyengine/cutoffstart.go cutOffStartRoles: compare it against every role whose start can be cut off, per the record's Check section. Is any role missing, or listed although another process resumes it? Does the way-forward wording hold for each listed role, i.e. does lym start it again while its work is due?"
  - "internal/beamcli/dobbydeps.go and internal/dobbyengine/loop.go tick: which dobbies and which conditions (probe tick, scheduling, autonomy level, holds, Notice wired) reach cutOffStartStep? Is there a worktree or setup where a cold agent is started but never checked? Does the doc.go wording match the gating?"
  - "cutOffStartStep and Runner.CutOffStarts failure paths: notice never deliverable, one unreadable run directory or lock probe error, StopStrand failing, a dobby restart losing cutOffPosted, and the window between the listing and StopStrand where an attach takes the run over. Can any of these leave the idle session standing or end a working one?"
  - "internal/dobbyengine/intake_test.go cut-off test: it stands in for a kill with runtime.Goexit, which runs deferred calls. Does the test still fail if the pending mark or the lock were wrong, and are the attach and finished-start clearing paths covered?"
---

Seed pass for round 1. These entries say where to look; none of them is a finding.
The answer key is the decision record, which holds only the Goal section (Expected and Check), and the run has no plan.
The diff is the single commit 8e1db5666. Its moves of sendStartPrompt, noticeStartPromptHeld and postRefusedReexec look like relocations for the file length cap; a reviewer can confirm they are unchanged apart from comment wrapping.
