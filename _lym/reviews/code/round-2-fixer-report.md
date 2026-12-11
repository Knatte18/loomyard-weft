---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1 (fixed): in `_lym/landing/summary.md`, the Design decisions bullet that opens "Mail across machines keeps the old check." now says the asking machine still refuses a reply from an orch the message was forwarded to.
  The reason it gives is that the Slack relay's envelope carries no holder field.
  It grounds the case in forwarding, which lets machine mail reach any strand (`internal/creelengine/forward.go:33-40`), and in `requireOrchSender`, which admits any orch (`internal/creelengine/crossmachine.go:135-140`).
  The struck clause about a forwardee that is no orch is gone.
  A new What changes bullet states that the machine reply guard's refusal now names the asking orch by its machine address in its way forward, which commit `b132004` changed.
  `machineinbound.go` and `crossmachine.go` are unchanged, as the ruling directs.
  `lym loom validate-description` reports ok.
  No commit: the change description lives under `_lym`, which this round does not commit, and the repository's working tree is clean.
  No test was added or changed, so nothing needed a red-check.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW: the new What changes bullet split the `Deliver` and `Confirm` bullets, which read as a pair. Fixed: moved the bullet after the `Confirm` bullet; the validator still reports ok.
- fix-proposal: no findings.

## Disputed

## Deferred

## Rulings
