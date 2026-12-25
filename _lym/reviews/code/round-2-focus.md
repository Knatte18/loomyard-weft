---
round: 2
focus:
  - "In lymnet/peerengine/windowshost.go, `farmOnMode`: follow each failure path (WSL address, SSH port, tailscale installed but logged out or stopped, discovery port) and settle whether the farm window opens and the status feed starts as the answer key asks, and whether each failure is still shown, logged and reflected in the exit code."
  - "In lymnet/peerengine/windowshost.go, `hostFunctions`, `farmFunctions`, `feedHostScript` and the loop of `farmFeedMode`: settle whether the discovery port is kept pointed for as long as the farm is on, and whether a failure in either script's feed or port step leaves a record a person can find, without adding a log line every minute."
  - "In the same scripts, `Send-Status`, `Stop-Feeder`, the feed loop and `farmOffMode`: settle what stays running after a hung feed or a stopped feeder, whether anything left can start WSL, and what a failed `wsl.exe --shutdown` or a failed process query leaves behind and tells the operator."
  - "The Windows setup revision is now 5, while the feed of the host's tailnet status exists from revision 4 on: check every test and caller that depends on either number, including internal/peercli/join_test.go, for a premise that no longer holds."
  - "Check the text that describes when the host's status file is written, when the farm window opens and how long the scripts wait, against the scripts: pattern/PATTERN-daemon-wakeups.md, pattern/PATTERN-peer-join.md (section The WSL bound), pattern/PATTERN-lym-files.md, docs/gate-farm.md, lymnet/peerengine/doc.go and lymnet/peerengine/setuprecord.go."
---
