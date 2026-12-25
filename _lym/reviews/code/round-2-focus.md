---
round: 2
focus:
  - "internal/shuttleengine/cutoffstart.go (readCutOffStart, CutOffStarts), stop.go (stopRecorded) and internal/dobbyengine/cutoffstart.go (cutOffStartStep): when StopStrand writes the outcome but the strand's status read or removal fails, or the process dies between the two, is the strand listed and ended on a later probe tick, with its line posted only once?"
  - "cutOffStartLine in internal/dobbyengine/cutoffstart.go, the comments on RunState.StartPending (internal/shuttleengine/rundir.go) and Runner.CutOffStarts, both cutoffstart.go headers and internal/shuttleengine/doc.go: is each claim about the session having no task true for a launch whose command line carries the prompt (empty PromptLine) and for a death after the prompt was submitted?"
  - "Every place that records a session only after its start returns: the relay answerer (internal/relayengine/answerer.go, started through internal/beamcli/dobbyrelay.go), the describer in a root-driven beam's worktree (drivenDescriber, wired in internal/beamcli/dobbydeps.go), and ensureSession in internal/loomshed/samplersession.go and internal/landingshed/prsession.go. Is a start cut off at each of these found and ended, without ending a session still starting or one some process will resume?"
  - "internal/shuttleengine/cutoffstart.go (CutOffStarts, recordStartFinished) and startRetryable in internal/shuttleengine/startupsetup.go: does one unprobeable run directory hide the other cut-off starts, and can a failure to clear the pending mark launch a second agent after the first took its prompt?"
---

Focus covers the open behaviour questions; the documentation-only items are tracked in the ledger.
