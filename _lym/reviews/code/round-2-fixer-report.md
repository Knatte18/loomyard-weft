---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed condition, a log that shows wsl.exe does not start with no one logged on, cannot be checked: the keeper points the port first (internal/gatecli/farmssh.go:223), so such a failure is logged as `WSL has no address` or a failed netsh (farmssh.go:208) and the hold is never reached. The added lines name those two entries instead; the rest of the proposed text stands."
---

# Round 2 fixer report

## Changes

- **F1**, `docs/gate-farm.md`, after the sentence that names `keeper.log`: added what to do when the farm does not answer after a reboot.
  It says to read the log, which entries point at `wsl.exe` not starting with no one logged on,
  that the task may then need the account's stored password set in Task Scheduler, and that a later setup run sets that back.
  Commits `747bb38c3` and `8b203b182`.
- The fix's claim that a later run sets a stored password back was read in step 7: it registers with `-LogonType S4U` and `-Force`.
- Whether `wsl.exe` starts under S4U at boot, and what it prints when it does not, is not verified on Windows.
- No test added or changed, so nothing was red-checked.
- `lym gate test --guards` passed before each commit.

## Self-check

- fix-code-correctness, MEDIUM (the log never says that `wsl.exe` does not start): fixed as proposed, merged with the fix-proposal finding, in `8b203b182`.
- fix-code-consistency: no findings.
- fix-proposal, MEDIUM (same defect): fixed differently, in `8b203b182`.
  The wording names both entries the failure can leave, not `WSL has no address` alone.
  Its side remark, that a task that never launches writes no entry, was not acted on:
  the added lines did not cause that case, and neither the review nor the ruling asks for a step for it.

## Disputed

## Deferred

## Rulings
