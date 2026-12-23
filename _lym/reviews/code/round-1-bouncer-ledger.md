---
round: 1
ledger:
  - key: farmlisten-unreadable-peer-served
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: summary-test-run-account-wrong
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: reedengine-doc-names-removed-bindings
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: confinement-category-without-live-key
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: comments-explain-code-by-removed-confinement
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised five findings.

- The one gating finding: `lymnet/farmlisten/socket.go` (`serveClient`, `exitedPeerRefusal`) only logs a `readPeer` error, so a lease or a repin from an unreadable peer is served where the base refused it. Its fix changes what the listener refuses.
- The change description, `_lym/landing/summary.md`, says no tests were run, though the gate ran the tiers, and does not name all the changed tests the gate left out.
- Leftovers of the removal: a `ServerPanes.Bindings` line in `internal/reedengine/doc.go`, the `CategoryConfinement` category with no live key, and comments in `internal/proc` and `internal/shuttleengine/claudeengine` that explain code by confinement.

The review rejected two candidates: resuming a strand whose stored pane line opens with `lym tenter run`, and the skip matcher keeping `Landlock` and `user bus`.
