---
round: 1
entries:
  - key: run-go-file-length-ratchet-not-lowered
    status: closed
    finding: F1
    reason: "d9f69b17d sets cmd/lym/filelength_test.go:54 to \"internal/shuttleengine/run.go\": 1906, matching wc -l of run.go at HEAD (later F3 commits do not touch run.go)"
  - key: bug-hunt-study-outcome-not-updated
    status: closed
    finding: F2
    reason: "228797be5 rewrites the preamble outcome in docs/research/bug-hunt-sessions.md and README.md line 65 to the requested four-of-twelve text naming shuttle-run-record-stale-save, status: open kept"
---
