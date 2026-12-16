```yaml
lens: leanness
outcome: reported
```

I reviewed the decision record and the support log through the leanness lens: what should move out of the record or be cut.

**MEDIUM — Auto-mode assumptions.** Most of this section repeats the Decisions.
- Evidence: each bullet restates a decision already settled in D1, D2, D5, D6, D7, D8, D9 and D10. Each also appears as an auto-pick in Q1–Q8 of the question ledger.
- Fix: keep each bullet to a one-line pointer to its decision id, such as "D1: `off` goes as a level (auto-pick)", and drop the paraphrase.
- The spec requires the section, so cutting it entirely is not an option.

**MEDIUM — D9.** It repeats D2's stall chain and the Scope's Out list.
- Evidence: D2 already lists chase, nudge, piecer and knock-off as core. The Scope's Out list already hands the stall causes to other tasks.
- What D9 adds: the module takes no stall, and its rationale, which reconciles the entry's Idea against the operator's decisions.
- Fix: keep D9 as one sentence ("The module takes no stall") with that rationale. Move the "stall watch's open holes" clause to the support log. It is deliberation narrative, already covered by the Scope and the Constraints.

**LOW — D4 rationale.** "The operator found the table mixing…" restates the Goal and the entry. The new row's justification ("says who carries it end to end") is enough.

**LOW — D3.** "Go's `accept-held` branches in `internal/arbiterstop`, `internal/loomcli` and `internal/sheddriver` go" enumerates call sites. That is plan-level detail the rubric says to leave to Plan-Write.
- Fix: state "every `accept-held` branch goes and `held` leaves the verdict set" without naming packages.
- If the line stays, move the package list to Notes for the plan writer.

**LOW — Notes for the plan writer.** The second bullet adds nothing.
- Evidence: it names `internal/hubgeom/autonomy.go` and `internal/beamcli/autonomytoggle.go`. D11 already covers the toggle.
- Fix: cut the bullet, or keep only the first.

**LOW — Constraints, settings defaults bullet.** It duplicates D2's default claims at length.
- Evidence: D2 already says each default keeps today's behaviour.
- Fix: keep the evidence (file and default value) here and shorten D2 to a reference. Both may stay, but trim one.

**LOW — Open risks.** The second and third risks are consequences of decisions, not questions for the parent.
- The RELAY sender risk: an orch whose prompt predates the landing misreads relay mail until its next start. This is a rollout note. It could become a Constraint or a plan note saying the orch role text and the sender land in one change.
- The halts behaviour-change risk: cold agents and Slack posts now start at `halts`. This is already stated as an operator decision.
- Risks that need no parent call add noise to the risks the Discussion-Review perch raises. Keep only the D9/Idea conflict.

**LOW — Support log, Interview Turn 1.** It restates the exploration findings, which `relevant.md` and the decisions already carry. Its length is acceptable for the support log; no action needed.

Checked and kept:
- D4's table is a requirement the plan writer needs.
- D12's glossary lines are required by the prompt's glossary rule.
- D10's notice content is a requirement.
- The tool-fact Constraints (`lym creel post`, the intake start verb, the missing triage verb, the 280-character cap) are pinned facts the design rests on.
- No rejected alternatives leak into the decision record.

No further tool calls were made.
