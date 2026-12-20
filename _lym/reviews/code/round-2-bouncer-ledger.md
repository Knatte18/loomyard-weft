---
round: 2
ledger:
  - key: lasting-absent-store-still-waits-on-lock
    rounds: [1]
    status: resolved
  - key: lockfree-read-keeps-mid-replay-store
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: bolt-lock-holder-not-addressed
    rounds: [1, 2]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: override-share-of-whole-untested
    rounds: [1]
    status: resolved
---

Round 1 raised four findings. Round 2 resolved two and carried two.

- `lasting-absent-store-still-waits-on-lock`: resolved. `Renderer.read` reads again without the lock once the wait runs out, and tests pin both lasting hub states.
- `lockfree-read-keeps-mid-replay-store`: open. The rulings narrowed it to a rewrite of `read`'s doc comment with no new lock and no code change; the rewrite had not landed by round 2.
- `bolt-lock-holder-not-addressed`: open and not gating. Rulings arbiter-r1-827d24 and parent-cdd87b accept the gap, with a follow-up board note; the parent holds the finding, and no Added after Discussion entry records the drop.
- `override-share-of-whole-untested`: resolved by the held-lock tests with `heddle.lym_override` on.
