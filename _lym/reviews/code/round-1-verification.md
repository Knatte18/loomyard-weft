---
round: 1
entries:
  - key: repeated-literals-against-code-conventions
    status: closed
    finding: F1
    reason: "d36a631be deletes farmWatchMode from setup.go and uses one exported peerengine.FarmWatchMode (sshwords.go, also used by cmd/lym/farm.go and farmserve); farmLogonLog in windowssetup.go is built from netdirs.FarmUserName; WSLDistroEnv and WSLInteropPath are exported once from internal/desktoplauncher/locate.go and used by termwindow.go and peercli/start.go, with no duplicate left."
---
