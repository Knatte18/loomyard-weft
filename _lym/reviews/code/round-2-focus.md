---
round: 2
focus:
  - "In `lymnet/peerengine/windowshost.go`, `Update-Playing` inside the constant `farmGamingFunctions`: when a report fails or is skipped, how often is `wsl.exe` spawned afterwards, is the report still tried again, and do the function, its comment and the sentence on gaming mode in `pattern/PATTERN-daemon-wakeups.md` agree with the Backoff rule there?"
  - "In `lymnet/farmserve/peerservice.go`, the event case of `RunPeerService`: which writes to the peer record reach `Discovery.Kick` and `keeper.retry`? Settle it both for the minutely gaming report and for a write that leaves the content unchanged, as `peerengine.Start` can make when `lym peer start` runs."
  - "In `internal/peercli/gaming.go`, `runGaming`: on which machines is a change refused (no WSL, own-user mode, WSL with no farm role), does each refusal name a way forward that works on that machine, and do the help, `doc.go` and the tests in `internal/peercli/cli_test.go` match?"
---

The entries cover the areas where the next round's new text has not had a fresh review.
