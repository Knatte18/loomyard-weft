```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the goal points of the decision record, which has no plan and no `Added after Discussion` entries.

**Decisions (goal points of the board entry under `## Goal`, decision-record.md:3-11):**
- **G1:** a `[run watch]` line saying the run is halted at Code-Bouncer must stop reaching the orch after the arbiter has already settled the round. In the reported case the orch acted on that line and contradicted the arbiter's accept.
- **G2 (Idea):** before the run-watch line naming an escalation is forwarded, read the round's `round-&lt;n&gt;-circling-decision.md`. When it says `settled: true`, forward the arbiter's settled line instead, or nothing.
- **Added after Discussion entries:** none.

**Changes mapped to decisions:**
- **C1** `shedadapters.DecidedEscalation` (circling.go:281-300) reads the latest round's escalation record and decision file. Traces to G2 and G1. The condition is wider than G2's: it treats any decision file as decided, settled or pending (see F2).
- **C2** `relayengine.RunStatus.EscalationDecided` (relayer.go:93-95) and the new drop branch in `settledStop` (settled.go:67-69). Traces to G1 and G2. The branch also drops review and budget escalation posts and notices, not only run-watch lines (see F1).
- **C3** `pairRunState` fills `EscalationDecided` for an awaiting run at a Bouncer row (dobbyrelay.go:156-164). The early return on a missing or erroring status (dobbyrelay.go:149-151) comes with it. Traces to G2: this is where the relay reads the decision file.
- **C4** Test rows: relayer_test.go rows `EscalationWhoseRoundIsDecidedIsDropped`, `HaltLineWhoseRunStillAwaitsItsDecisionGoesOut` and `HaltLineWhoseEscalationIsDecidedIsDropped`; circling_test.go `wantDecided`. Forced by C1 and C2.
- **C5** Docs: docs/overview.md:2687-2688, relayengine/doc.go:88-89 and the `settledStop` doc comment (settled.go:35-36). Forced by C2, since they describe the drop rule the change alters.
- G2's choice between "the arbiter's one settled line instead, or nothing" is met by the "or nothing" branch (C2 forwards nothing). That is within the goal's own wording.

**Per decision:**
- G1: C1, C2, C3 (C4 and C5 forced).
- G2: C1, C3, C2, with the condition widened (F2).

**Findings:**

**F1 — MEDIUM, scope.** Location: internal/relayengine/settled.go:67-69.
- Summary: the new drop also silences review and budget escalation run posts and notices whose run awaits with a decision file present. The goal asks only about the run-watch line that names an escalation.
- Evidence:
  - The goal names only "a run-watch line naming an escalation" (decision-record.md:9-10).
  - In settled.go, the branch at lines 67-69 runs for every item that reaches it. That includes `KindRunPost` and `KindRunNotice` items with an escalation stamp (settled.go:49-55), and the branch runs before the stamped-halt comparison at line 70.
  - The test row `EscalationWhoseRoundIsDecidedIsDropped` (relayer_test.go diff line 56) pins this wider drop.
- Fix: limit the `EscalationDecided` drop to `KindRunWatch` halt lines. Otherwise, defer to the parent for an `Added after Discussion` entry that licenses dropping escalation posts and notices.

**F2 — LOW, scope.** Location: internal/shedadapters/circling.go:281-300, and internal/relayengine/settled.go:67.
- Summary: the drop fires on any decision file, including an unsettled pending one. The goal's Idea conditions on the file saying `settled: true`.
- Evidence:
  - decision-record.md:10 says "When that file says `settled: true`".
  - circling.go:295-299 returns `decided`, which means only that the file exists, whatever `settled` says.
  - The change description (summary.md, Design decisions) argues the case: the Bouncer writes `settled: true` only once the row runs again, so a `settled: true` check would have missed the reported case. On that argument, G1 justifies the widening.
  - No `Added after Discussion` entry records the departure from the Idea's condition.
- Fix: keep the code. State the departure from the Idea's `settled: true` condition in the commit message or the change description as a deliberate reading of G1, so the deviation is recorded.

Tool calls: none. Context already held the decision record, all diff pieces, the change description and the commit message.
