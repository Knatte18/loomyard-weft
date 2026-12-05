---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1 (commit `c338c35b8`): in `internal/orchengine/restart.go`, the Info line `strandNotLive` logs when `next.Strand != st.Strand` now reads "orch: the watcher follows the orch's strand after its session ended in its pane".
  The Info line `restartOnTurnEnd` logs in that case now reads "orch: the watcher follows the orch's strand after the restart".
  Both hold whether the restart ran or another bring-up replaced the strand.
  The `previousStrandGUID` and `strandGUID` fields, both return values and the `next.Strand == st.Strand` drop lines are unchanged.
- No test asserts either log line, and the finding is a wording change, not a coverage gap, so no test was added or changed and no red-check applies.
- `lym gate test ./internal/orchengine ./internal/orchcli` passed at tier0: 722 passed, 0 failed.
  `lym loom lint-comments --base 1ea65bffe` reported ok.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
