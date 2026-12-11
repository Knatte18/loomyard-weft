---
round: 1
entries:
  - key: control-char-in-stored-line-escapes-tenter
    status: closed
    finding: F1
    reason: "b43e03810: launchStrandLocked (internal/reedengine/spawn.go:135) fails on a control character in the payload before any send-keys, covering the script-write-failure path of every replay; the check sits there instead of in revivalLine, and a sourced script never reaches the line editor."
---
