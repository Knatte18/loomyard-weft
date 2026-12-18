---
round: 1
focus:
  - "Every caller of orchcli.BeamDown, which now ends the dobby through runproc.SuspendRole: beamcli stop (internal/beamcli/cli.go), root-drive (internal/beamcli/rootdrive.go), batten cancel's StopBeam (internal/battencli/cancelcmd.go) and the Down seam in internal/loomcli/pawlwiring.go. For each, is the end a stop, a cancel, a teardown or a hand-over, and does the loop's mark match what the record's Idea, EndNotice.Resumes' comment and the commit message say about that kind of end?"
  - "The other ways a dobby or its loops are ended (beam stop --all, stopBeamDobby in internal/loomcli/pawlwiring.go, internal/pairteardown, internal/fabriccli/anchordeps.go, lym dobby verbs, batten cancel's own run end): which should be resumed by a next driver and which left halted, and does each do so?"
  - "Trace a beam stop to the next dobby's re-step for both batten and loom runs. Can the loop reach a stop that carries neither mark, for instance because its step child, also below the dobby, dies before the loop's own signal is handled, or because the signal is delivered late? Do landed runs' cleanup rows and prompt-driven runs, named or implied in the record's Seen section, get resumed?"
  - "The resume_stop rule in internal/sheddriver/driverules.go: its place in the rule order, the re-step cap it shares and how RepairCount is counted and reset across repeated stops, and whether the earlier or later rules can hand back or notify the parent for a resumable stop first."
  - "Consumers of the new ResumeStopCause beside the driver: the Deliberate classification in internal/loomcli/looparm.go and what internal/reportengine and internal/loomengine/anomaly.go then record for a resumed stop, plus any prose or stencil that lists the stop causes, loop envelope keys or the hand-back cases."
  - "Do the package docs and comments agree with one another after the change, including internal/orchcli/doc.go's sentences on which runproc function each end goes through, and the BeamDown and endDobby comments for callers that are not a plain stop?"
  - "Test reach: does any test fail if BeamDown goes back to EndRole, or if a cancel or hand-over path suspends? Were the integration-tier tests touched by the EndedBy signature change run?"
---

Seed pass. The diff is one commit. The decision record holds only its Goal, taken from the board entry: its Scope, Decisions and Constraints sections are empty and there is no plan, so the Goal is the whole answer key.
The first entry comes first because the change sits in a function with several callers, while the commit message and the Idea speak of the beam stop.
