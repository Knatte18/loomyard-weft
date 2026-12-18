---
round: 1
focus:
  - "`DecidedEscalation` counts a decision file as decided whether `settled` is true or false (internal/shedadapters/circling.go). Trace every writer and reader of the circling decision, including `PendingCirclingDecision`, and settle whether any path leaves a run awaiting with an escalation record and a decision file while the parent or anyone else still has to act, so that dropping the halt line or escalation would silence a stop nobody else reports."
  - "Settle whether the decision that `DecidedEscalation` reads always belongs to the stop being judged: how `LatestRound` picks the round compared with `ResolveRound` in `pendingEscalation`, and whether a later stop on the same row and round (a resume that halts or re-escalates, a rewound or reset row, leftover files from an earlier run) can meet an older escalation record and decision file."
  - "`pairRunState` (internal/beamcli/dobbyrelay.go) now resolves the review row and run directory itself. Check that `loomrecipe.BouncerRunSubdir` and `loomengine.LoomReviewsDir(pair)` name the same directory the Bouncer row writes to, for every review row and recipe that can escalate, and what an error from either new read does to the drop decisions that depended only on run state before."
  - "Check whether the new wiring in `pairRunState` is exercised by any test, given that the relayer test injects `EscalationDecided` directly and the circling test calls `DecidedEscalation` alone."
  - "The goal reports a `[run watch]` halt line reaching the orch after the arbiter's accept. Trace all paths by which that line or an equivalent escalation notice reaches the orch (relay forward, direct post when the relay is down or its tick record is stale, any path that skips `settledStop`) and settle which of them the change covers, and whether the added statements in docs/overview.md and internal/relayengine/doc.go and settled.go match that."
---

Seed focus for round 1, from the decision record (only its Goal section is filled), the single commit and its diff. No verdict is implied by any entry.
