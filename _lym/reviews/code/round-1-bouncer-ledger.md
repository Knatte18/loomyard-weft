---
round: 1
ledger:
  - key: ahead-setter-retry-wiring-unpinned
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: board-push-class-comment-overstates-restep
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: retry-comment-wrong-lock-holder
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: retry-wait-ignores-cancel
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: summary-omits-finalize-reclassification
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised five findings, all open.

- **Gating:** the retry in `aheadOfSetter` (`internal/loomcli/aheadwiring.go`) is tested only through the helper with a fake write. Neither the wiring nor the premise that a no-change `SetAheadOf` pushes a standing commit is pinned.
- **Comments:** the `TransientBoardPush` doc (`internal/shedengine/transient.go`) and the `writeThroughDeferredPush` comment each state something the code does not bear out.
- **Cancel:** the retry wait reads no cancel. Its suggested fix either changes the helper's sleep argument or documents the bounded wait.
- **Description:** `_lym/landing/summary.md` does not say that Finalize's done mark now fails as a transient too.

The reviewer rejected one scope finding, that classing every `ErrPushDeferred` is unrequested; only the description's silence was kept.
