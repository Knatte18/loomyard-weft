---
verdict: CONTINUE
rationale: "F2 (MEDIUM, decision) cites a violation of the declared PATTERN-peer-join text (discovery only on tailnet addresses), which makes it gating and unrelabelable below BLOCKING, so the loop continues; no other finding is gating (F4, F6, F7 are LOW design; F1 is MEDIUM decision)."
---

Round 1 carries 7 findings: 0 BLOCKING, 2 MEDIUM, 5 LOW.

By the plain decision rule only `design` findings at MEDIUM or worse gate, and the design findings F4, F6 and F7 are all LOW. That alone would converge.

The declared-change rule overrides it. F2 says the production `lym farm peer-service` mode can bind and dial loopback addresses through `-test-listen` and `-test-peer`. It cites PATTERN-peer-join in its declared text, "discovery only on tailnet addresses". That is a finding citing a violation of a declared entry. It is gating, and I may not downgrade it or relabel its class to a non-gating one. The entry wins over the decision rule, so the verdict is CONTINUE.

No finding was relabelled, so there are no departed finding IDs. F1 cites D12 and the pattern's WSL bound only as a place to record the gap, not as a violation of a declared entry text. It stays a MEDIUM decision finding that does not gate.

The review has no `## Focus departures` section, so there is nothing to ratify or reject.
