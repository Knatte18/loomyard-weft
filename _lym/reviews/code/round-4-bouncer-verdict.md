---
verdict: CONTINUE
rationale: "Round 4 carries two BLOCKING findings, F1 (design, on key credentials-file-stand-in-written-by-hand, open since round 2) and F2 (consistency, a new key on the stale change description); no fix for F1 has been tried yet because the parent's ruling arrived this round, so there is no circling, and F1 is gating on an open key."
---

Both findings are BLOCKING, so the loop continues.

- F1 maps to `credentials-file-stand-in-written-by-hand`.
  The key was open in rounds 2 and 3 and is still open.
  Round 3 held it as a `decision` awaiting the parent; the parent has since ruled it in scope, so it is now `design`.
  The round's fixes did not touch `loginWithToken` or `TestUsageEndpoint_Contract`, so no attempted fix has failed.
  That is no circling: the key has had no fix round yet.
- F2 maps to the new key `summary-describes-deleted-both-windows-recording`, a consistency finding.
  It is BLOCKING, so it needs a fix, and it is not gating by class.
- F1 of round 3's key `both-windows-recording-written-by-hand` is resolved by the review's own prior entry.
- No finding is relabelled, and the review has no `## Focus departures` section.
