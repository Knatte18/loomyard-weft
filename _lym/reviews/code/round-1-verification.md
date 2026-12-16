---
round: 1
entries:
  - key: nested-tmpdir-not-executable
    status: closed
    finding: F1
    reason: "347d42c1f adds startTempDir, so a start inside a tent takes the session's own TMPDIR for both values[PlaceholderTmpdir] and TempDir; comments are updated (also a27699625), and the nested-start test, with its own owner since ff0b0c4cd, writes and runs a script in TMPDIR (read, not run here)."
---
