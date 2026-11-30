---
round: 2
focus:
  - "internal/pairteardown/skip.go#settledForSessionDown, with registeredBattenAlive in internal/pairteardown/teardown.go and the CloseParked wiring to reedcli.DownWorktree: does the dobby's own close of a parked run succeed while a live dobby record stands under the run's parent and batten's status reads running?"
  - "internal/pairteardown/skip.go#settledForSessionDown: from a resume until the park mark's clear is committed, can a hand `lym reed down` with no pause end a live Go driver or step loop?"
  - "internal/dobbyengine/parked.go, settleParkedRuns' close condition: is a resumed run whose child driver lock is held safe from a close when its dependency reads pending again?"
  - "internal/dobbyengine/parked.go, noticeParkResumeCap: how often does a repeating post or record failure log, judged against PATTERN-child-processes' log levels?"
  - "internal/dobbyengine/parked.go, resumeParkedRuns: what does a failed ResumePass spawn do to the resume count, the Closed mark, the slot count and the cap notice?"
  - "Do tests reach the real readings and branches: DependencyPending, NoSlot and ChildDriverLockHeld in internal/battencli/dobbyreads.go DobbyRuns; the close, memory-drop, resume-gate, spawn-failure and notice-retry branches of internal/dobbyengine/parked.go; the parked skip in severeHalts; and a tier2 dobby close of a parked run?"
  - "The parked seam in internal/pairteardown/teardown.go: can a read failure unrelated to the park mark fail `lym reed down` for a run that is not parked?"
---

The entries name the areas the next fix is expected to change.
