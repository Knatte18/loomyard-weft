---
round: 2
focus:
  - "internal/loomcli/landingparentlock.go parentLockDeps ConsumePause, internal/landingshed/parentguard.go parentGuard.ensure (ErrPaused case), internal/landingshed/stuck.go halt, internal/shedengine/run.go blocked persist of a halting Stuck: when a pause_after naming the row ends the parent lock wait, is the clear of pause_after and pause_after_by written in the same write that records the halt, so a cancelled ctx (halt returns the cancellation error, not a Stuck), a failed blocked persist or a step dying between writes cannot lose the operator's pause? Check every row that calls ensure (Publish, Finalize, the parent-merge rows)."
  - "Wherever the clear of pause_after moved or changed this round: do contracts/specs/loom-status-spec.md (pause_after key-table row, the line saying pause_after stays recorded across a halting outcome, the closing labels paragraph) and the Status field-ownership comment in internal/shedengine/status.go describe where pause_after and pause_after_by are cleared, and does _lym/landing/summary.md's Design decisions text describe it without claiming it matches the engine's fired --before or --after, which clears all four condition keys and records paused?"
  - "internal/landingshed/parentguard.go parentGuard.ensure ErrPaused case: when a pause ends a lock-queue stretch (lock free, another run's turn first), holderSlug is empty; does the rendered halt note and way forward read sensibly and name no empty holder?"
  - "_lym/landing/summary.md: does the change description account for changed tests the verify call did not run, naming TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet in cmd/lym and the call that runs it?"
---

Focus restates sites from the round-1 review's open work, so the reviewer can check the fixes against the code.
