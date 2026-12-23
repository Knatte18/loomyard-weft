---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The proposed sentence, \"before that handoff exists\", passes the comment line-length limit of 120, so the sentence says \"before it exists\"; the rest is as proposed."
---

## What changed

- F1: the help of `lym beam start` in `internal/beamcli/cli.go` now says "else starts from the last handoff" (commit 49244d5da).
- F2 (fixed differently): the `# Cycle mode` section of `internal/orchengine/doc.go` now says "Both modes write the handoff first, and neither clears or compacts before it exists, non-empty, at a turn end." (commit d50ff87e3).

No test was added or changed, so none was red-checked.

## Self-check

No lens reported a finding:

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

## Deferred

## Handed to the parent

## Rulings
