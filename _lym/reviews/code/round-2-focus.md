---
round: 2
focus:
  - "internal/autonomyengine/wait.go#batchHeldNotice and its caller in mailbox.go: does a held-turn notice stay on its way to the orch when the run's autonomy level is off or unread, as PATTERN-autonomy-module requires?"
  - "internal/autonomyengine/wait.go#batchHeldNotice with releaseWaits: can one agent's wait produce two run posts, one of them stale, around heldWaitBound?"
  - "internal/autonomyengine/release.go#offer and offerDrafts: do the mailed offer line and the stored fingerprint describe the same board state when a project member leaves draft between the two board reads?"
  - "internal/dobbyengine/runnotice.go with nudgeTakesIdle and knockoff.go: does every idle episode reach the nudge, a piecer or the orch, including after the level drops to off and under a declared wait, and does a test catch a break in that?"
---
