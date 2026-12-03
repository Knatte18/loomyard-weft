---
verdict: CONTINUE
rationale: "Round 1 carries gating design findings at MEDIUM (F1 delta hides worktree bytes git judges unchanged, F4 no end-to-end test of the base-tree layout); no finding is BLOCKING and no class or severity is relabelled."
---

The latest round holds two `design` findings at MEDIUM, F1 and F4, so the decision rule gives `CONTINUE`.
F2, F3, F5 and F10 are `consistency` and F6 to F9 and F11 are LOW, so none of them gates.
No finding is relabelled.

The review's `## Focus departures` section lists one departure, the tree store integrity probe for shallow, partial-clone and SHA-256 callers.
It is ratified for the SHA-256 and shallow cases, which the review reasoned from the code.
It is rejected for the partial-clone lazy fetch during `rev-list --objects` and for the server's global git config on `checkout-index`, which were not run in a repository; round 2 focus carries both.
