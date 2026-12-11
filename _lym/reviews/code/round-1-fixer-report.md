---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed word `landing` still names less than the change can break: hibernation (`internal/hibernatecli/deps.go`), fabric moves (`internal/fabricengine/moverecord.go:75`), pair teardown (`internal/pairteardown/skip.go`) and tender net ops (`internal/tendercli/deps.go`) also judge records through `ProcessAlive`, and none of them is landing. The blast radius is `liveness`, which covers every record that `ProcessAlive` judges."
---

# Round 1 fixer-report

## Changes

- **F1** (fixed differently): in `_lym/landing/summary.md`, `## Merge danger`, `**Blast radius:** parentlock` became `**Blast radius:** liveness`.
  The `**Door:** two-way` line is unchanged.
  The review proposed `landing`, but the self-check's fix-proposal lens showed that callers outside landing also judge records through `ProcessAlive`.
  `lym loom validate-description` returned `"ok":true` after the last edit.
  The file lies under `_lym`, so no commit was made: this round commits nothing to `_lym`, and the fix touched no file in the working tree.
  The change touched no code and no test, so there was nothing to red-check and no comment lint to run.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal, MEDIUM, `landing` names less than the change can break: fixed, by widening the blast radius to `liveness` (folded into F1 above).

## Disputed

None.

## Deferred

None.

## Rulings

None.
