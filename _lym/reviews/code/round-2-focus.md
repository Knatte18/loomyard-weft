---
round: 2
focus:
  - "internal/reedengine/bindings.go#repinStaleBindingsLocked: the status formats are server-global while each session has its own status line count (pinGeometryOptionsLocked in windowsize.go sets it on one target). Does every running session that an older build pinned at three lines show the action row after the first reed op of this build, and are sessions that should keep their own status setting left alone? Does a test in bindings_test.go cover it?"
  - "internal/testkit/tmuxrec/testdata/ (session-ends.json, session-not-started.json, session-paste.json, session-start-stop.json): was every changed line produced by a real recording run, and does each file's source block name that run, its date and the tmux version, as PATTERN-test-stand-ins asks?"
  - "_lym/landing/summary.md (Merge danger section) and docs/overview.md (the slack module entry, the reed watchdog line, the beam entry and the autonomy section): does each statement agree with what the code does on upgrade, on revert, when an older build boots or attaches, and with the one-button-per-level autonomy bar?"
---
