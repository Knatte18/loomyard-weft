---
verdict: CONTINUE
rationale: "Round 1 carries three BLOCKING findings (F1 tenting restart stops the session before the tenter check, F2 no SessionResumer/SessionID guard on the tenting restart, F3 Bolt's git common dir unreachable from _tenter/) and two further MEDIUM design findings (F4, F6); no relabels, no focus departures to ratify."
---

Round 1 is the first round; there is no prior ledger.

The review raises 11 findings: 3 BLOCKING, 5 MEDIUM, 2 LOW, 1 NIT.
Gating under the decision rule:

- F1 (BLOCKING, design): `restartOnTentingChange` runs `stopForRelaunch` before the tenter check, so a refused start ends idle runs as died and removes the orch's strand.
- F2 (BLOCKING, design): the tenting restart has no capability guard, so a codex run or a run with no SessionID is stopped and then ends as died.
- F3 (BLOCKING, scope): Bolt's `.git/hooks` and `.git/config` live in the weft repository's common dir, which no placeholder names, so `_tenter/` cannot make them read-only. BLOCKING, so gating regardless of class.
- F4 (MEDIUM, design): a relaunch never updates the strand's Warning.
- F6 (MEDIUM, design): the operator launch starts unconfined when `ForAgent` fails on an unreadable policy.

Non-gating: F5 and F7 (MEDIUM, scope), F8 (MEDIUM, decision, for the parent: whether the hub-wide grants move is the operator's hand edit or built into areaengine), F9 (LOW, design), F10 (LOW, consistency), F11 (NIT, consistency).

No finding's own entry shows a mislabel, so no class or severity is relabelled.
The review has no `## Focus departures` section, so there is nothing to ratify or reject.
No finding cites a `PATTERN.md` entry as violated; F7's fix mentions PATTERN-fabric-boundary only as a possible constraint on the fix, and the review's Rejected section declines a PATTERN-sole-parsers claim.

Verdict: CONTINUE.
