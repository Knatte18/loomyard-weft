---
round: 1
ledger:
  - key: farmlisten-peer-held-by-pid-only
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: farm-listen-verb-allows-tented-start
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: farmlisten-placement-unbounded-in-serveclient
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: pattern-gate-farm-tented-clauses-holders
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: peerworktree-error-without-way-forward
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: farmlisten-empty-placed-worktree-matches
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 raised six findings on the tented-peer check at the farm socket.
The review holds that the diff does what the amended entry asks, and that none of the findings blocks.

The one gating item is the peer's identity.
The listener keeps only the connect-time pid and reads `/proc` after the first message, while creel also holds a pidfd and checks that the peer is still alive.
Its fix adds a pidfd, a gone check and a new refusal, so the new text needs a fresh review.

The rest are local: a missing tented-start refusal on `gate farm listen`, a placement call with no context or timeout, two clauses in `pattern/PATTERN-gate-farm.md` that do not name what holds them, a way forward missing from some placement refusals, and an empty placed worktree passing the comparison.

The review rejected two further points: the unchanged `PATTERN.md` index line and the `strandbroker` package doc's opening paragraph.
