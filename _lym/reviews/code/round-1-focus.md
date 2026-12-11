---
round: 1
focus:
  - "internal/pairteardown/reedsession.go and internal/reedengine/serverlock.go: does fabriclayout.HubLogsDir(t.prime.HubPath) resolve to the same lock file as the Geometry.LogsDir that session boots and Down lock, in every hub layout pair teardown can run in?"
  - "internal/reedengine/overlay.go endSessionByNameVia: the server lock is now taken before has-session and blocks. Can any caller already hold it, or hold another lock in an order that can deadlock? What does the lock cover during reapSessionVia and the socket-file wait, and for how long can sibling boots stall behind it?"
  - "internal/reedengine/overlay.go EndSessionByName: does the throwaway Engine set every field that socketProcesses and what it calls read, so the production scan finds the same processes an ordinary Engine would? Does any test exercise this wiring, given that the tests pass a scan in directly?"
  - "internal/reedengine/overlay.go doc comment on EndSessionByName: do its statements still match the code, including that an absent session 'touches nothing' now that the lock directory and file are created first, and the wording of when the server is killed?"
  - "internal/reedengine/serverlock.go noReedSessionLeftLocked and tmuxconf.go endServerWithoutReedSessionLocked: do the 'counts as reed's' wording and the listing the code runs agree? Do all callers of each Locked function hold the server lock? Does the boot-refusal path behave correctly when the listing fails while the refused boot's own server still holds the socket?"
  - "Scope: is there another kill-server or empty-server decision in the repository that ends the hub's shared server without the server lock or the listing rule, and do other docs or comments still describe the old behaviour?"
  - "internal/reedengine/endsession_test.go and tmuxconf_test.go: would each new case fail if the lock or the listing rule were removed from the path it names, and do the new cases repeat coverage that the Down table already gives the shared rule?"
---

Seed focus for round 1, drawn from the committed diff and the goal in the decision record.
The record's other sections are empty, so no ruling settles any of these questions.
