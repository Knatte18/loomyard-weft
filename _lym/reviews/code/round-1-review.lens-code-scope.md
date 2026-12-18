```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to a goal point of the board entry, and each goal point to the changes that build it.

**Goal points.** The answer key is the decision record alone. Its Scope and Decisions sections are empty and it has no `Added after Discussion` entries.
- G1: route a question the answerer may never settle, such as a raddle approval, straight to the orch.
- G2: send the orch one item per question, not a run post beside it.

**Per change**
- C1, the relay routing: `answererMaySettle` and its guard in `offerAnswerer` (`internal/relayengine/answerer.go:203-215`) → G1.
- C2, the `agentname.RoleRaddle` constant, with `raddleRole` now aliasing it (`agentname.go:65-66`, `raddletable.go:21`) → forced by C1. The relay must match the role through `internal/agentname` (PATTERN-agent-addressing "Agent name").
- C3, the raddle-question step in `TestRelay_AnswersAQuestionAtEveryLevel` (`answerer_test.go:208-222`) → forced by C1, as its test.
- C4, parent mode in `raddleProposeVerb` and `raddleApproveVerb`: no waiting notice is posted and none is required. Their doc comments and cobra help text change with them (`raddleverbs.go:108-110, 135, 164, 186, 281-301`) → G2.
- C5, the `raddleverbs_test.go` notice table and the `AParentModeProposeNeedsNoNotice` row → forced by C4.
- C6, the parent-mode text in `raddleModeRules` (`raddletable.go:89-91`) → forced by C4. The old text told the agent that `raddle-propose` tells the parent.
- C7, the raddle-approval hand-on rule dropped from `autonomy-answerer.md` → forced by C1, since the answerer no longer receives those questions.
- C8, `docs/overview.md` at both sites and `relayengine/doc.go:40-41` → forced by C1 and C4, which made the old descriptions stale.
- C9, the trigger in `orch-role.md` and the rewrite of `role-raddle-split.md` → forced by C4 and C1.
  - The `waits for your approval` line the file used to key on is no longer posted.
  - The raddle question now arrives directly or as a plain `[relay] question` forward.
  - The broader trigger catches every raddle question, so the paragraph on the second ask, the record amendment, is forced too. Before the diff that ask reached the orch through the answerer's hand-on, under the generic question rules.

**Per goal point**
- G1 ← C1, plus forced C2, C3, C7, C8, C9.
- G2 ← C4, plus forced C5, C6, C8, C9. The relay half of G2, one item instead of a question plus an answerer hand-on, also comes from C1.

No goal point is left unbuilt. Every change traces to a goal point or is forced by one.

**Findings**

1. Severity LOW · class `scope` · location `internal/relayengine/answerer.go:212-215`
   - Summary: the guard keys on the sender's role, so every raddle-agent question skips the answerer, not only questions the answerer may never settle, which is the class G1 names.
   - Evidence:
     - G1's wording is "a question the answerer may never settle" (`_lym/discussion/decision-record.md:12`).
     - The parent-mode raddle seat renders the operator-ban line, which sends the agent's other questions to its parent ("Put every question you would ask the operator to your parent this way", `contracts/stencils/parent/parent-directive-operator-ban.md:4`; `internal/seatengine/prompt.go:113`, where `Directive(..., table.Interactive)` is false in parent mode).
     - So a clarifying question the run's records answer also goes straight to the orch.
   - The landing summary owns this choice, under Design decisions: "Every question a raddle agent asks goes to the orch, approval or not". The goal's "such as" leaves room for it, so it is LOW.
   - Fix: either narrow the code comment, the doc lines and the summary to state the wider route as a deliberate choice, without the premise that a raddle agent asks nothing else, or defer the breadth to the parent.

Tool calls: none. My context held everything this lens needed.
