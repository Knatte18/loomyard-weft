---
round: 1
ledger:
  - key: keep-warm-cap-comment-stale
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: call-window-loosened-check-trailer
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
---

Round 1 raised two findings, both MEDIUM `consistency`; neither is gating.

- `keep-warm-cap-comment-stale` (F1): the comment on `brokerKeepWarmCap` in `internal/creelcli/smoke_broker_test.go` still says it covers every tented call, while some roles now take `brokerLoadedCap`.
- `call-window-loosened-check-trailer` (F2): the trailer for widening `brokerCallWindow` in 2a354a808 names the broker test only, not the git-shim and merge tests that need the wider window, and gives no measured cause. The fix is a new commit, never an amend. The review leaves unverified whether an empty trailer-only commit passes the commit checks; if not, the trailers go on the commit that fixes F1.
