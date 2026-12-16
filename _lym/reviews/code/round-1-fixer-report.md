---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed lines are added with \"reads as held by no process\" changed to \"can read as held by no process\": liveHolder (internal/shuttleengine/claudeengine/resume.go:327-335) reports held when the foreign pid matches a live local process whose start time cannot be read, or when the entry has no procStart."
---

## Changes

- F1: `internal/shuttleengine/claudeengine/doc.go` now states that the resume check and `SessionHolder` look the pid up in the reader's own PID namespace,
  so a live session registered in another namespace can read as held by no process.
  Commit 964f0223b.
  No code or test changed, so there was no test to red-check.

The gate (`lym gate test --guards ./internal/shuttleengine/claudeengine`) passed before the commit.

## Self-check

No fork returned a finding:

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

The fix-code-consistency report also notes, outside this fix and outside F1, that the comment on `sessionProjectDir` in `internal/shuttleengine/claudeengine/transcriptread.go` does not hold for a confined session read from outside.
The note is unverified by me and nothing was changed for it.

## Disputed

None.

## Deferred

None.

## Rulings

None.
