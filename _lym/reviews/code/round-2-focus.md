---
round: 2
focus:
  - "internal/orchengine/watcher.go recordSessionID, State.ExitRelaunch and its comment in internal/orchengine/state.go: does the mark's lifetime match the session it describes across a handoff cycle, refresh, distill, a first fill of an empty session id, and a resume (including whether a resumed session keeps its id in the provider's reading), and does a test pin the behaviour on a session-id change?"
  - "internal/orchcli/watch.go, the relaunch closure in watchCmd and restartExitRelaunched, with the tests in internal/orchcli/start_test.go: would a test fail if the dispatch on State.ExitRelaunch were broken for a marked or an unmarked session, and do the test names and rows describe what they exercise?"
  - "internal/orchcli/watch.go restartExitRelaunched and its callers restartOnTurnEnd and restartOnTentingChange: what happens to the restart and to the watcher when beamSlug or RenderExitRelaunchNote fails, for a resume and for a fresh restart?"
---
