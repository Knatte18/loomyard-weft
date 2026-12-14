---
verdict: CONTINUE
rationale: "The round-2 review carries four BLOCKING design findings (F1, F2, F3, F4), so the decision rule requires another round; F5 (MEDIUM, design) also keeps the earlier-round key reexec-idle-exit-vs-child-in-flight open."
---

The latest round has five findings, all class `design`: four BLOCKING and one MEDIUM.

- F1 keeps the earlier-round key `dev-mode-unbounded` open: the refusal of POSTs in dev mode does not hold once dev mode ends.
- F2 is new: a hub path handed to a dev-mode server survives into a later server.
- F3 is new: the hub path D3 resolves is a container, not a worktree root.
- F4 is new: D3's account-window read has no reader that the provider seam allows.
- F5 keeps the earlier-round key `reexec-idle-exit-vs-child-in-flight` open at MEDIUM.

No finding's class or severity was relabelled.
The review has no `## Focus departures` section, so there is nothing to ratify or reject.
F2 cites PATTERN-tent-exits and F4 cites PATTERN-shuttle-provider-seam.
Neither entry is in the declared changes list, and both findings are already BLOCKING, so the citations do not change the outcome.
