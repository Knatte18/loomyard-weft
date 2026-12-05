```yaml
lens: leanness
outcome: reported
```

Task: a leanness review of decision-record.md and support-log.md, looking for content that should be moved or cut.

**MEDIUM — Goal: the evidence list belongs in the support log.**
The Goal's four bullets of archived-record evidence (the Code-Bouncer hand-ons, the `farm-dotnet-warm-tree` tackler, the `landing-lock-rerun-waste` budget halt, `landlock-trial-binaries`) repeat the support log's Turn 2.
The Rationales of D3, D5, D6 and D7 restate them again.
Under the completeness-before-leanness test, only one sentence carries a fact the plan writer needs: "A busy parent lock is no halt: `parentlock` waits."
It grounds D5's scope.
Fix: keep that sentence, as a Constraint or in D5's Rationale, and drop the rest of the list from the Goal.
The Goal would then hold the frame bullets only.

**MEDIUM — Notes for the plan writer: they repeat relevant.md.**
All four notes are file pointers: `driverules.go`, `landnotice.go`/`triage.go`, `internal/intakeagent`, `timingstops.go`.
relevant.md lists each of them.
The spec says the code the writer read belongs in relevant.md, never in the decision record.
Two pointers are model hints and could stay as hints: triage.go as the model for the flush, and intakeagent as the model for the triage agent.
The other two duplicate relevant.md. Fix: cut those two, or cut the section.

**LOW — Scope "In": it mirrors Decisions one to one.**
Each In bullet restates a decision title (D1, D2, D3, D4, D5, D6, D9, D7, D8).
The Out list carries the real scope information.
Fix: cut In to the bullets that add anything beyond the decision titles, or to a single pointer line.

**LOW — Constraints: several bullets restate a decision's own text.**
- PATTERN-lym-files repeats D1's "a never-tracked cache under `.lym`, named by `lymdirs`".
- PATTERN-landing repeats D5's Bound ("waits on the parent lock").
- PATTERN-run-records repeats D4's "recorded in the run's records".
- The `--in-scope` bullet repeats D3's Bound.

Fix: keep each fact once, either in the decision or in Constraints.

**LOW — Auto-mode assumptions: a pure repeat of defaults stated in D1, D5 and D9.**
The repeated defaults are `beam.orch_wake_batched`, `beam.report_batch_min` 60, the transient set and `sonnet[medium]`.
The section is required, but each line could name the decision and the pick without restating the value, so the value lives in one place.

**LOW — D3 Rationale: a forward cross-reference that adds nothing.**
"The arbiter is already a cold one-shot agent with its own model key, which D9 counts as the right seat for these calls" is restated by D9's seating table. Cut it.

**LOW — D9 seating table: two rows describe no change.**
The two orch rows ("a hand-back the arbiter or tackler could not settle…" and "release order, projects…") are deliberation output.
The Bound already says what the triage agent may not touch.
They could move to the support log's Rejected alternatives, which already holds "Cold agents for hand-backs…".
They are harmless as a bound, so this is emphasis only.

**LOW — Open risks: the D9 risk half-repeats D9's Bound.**
"Without the orch's view of running work" is new and should stay; the rest of the line is fine.

Outside my lens:
- **D1:** "which a run may set in its `run_settings`" is an untested claim. The settlement table's set-other-key row governs that write, so the sentence is either redundant or needs that row named.
- **D1 and D2:** the `darn-from-triage` change has D9 emit `lym-settle` events for triage outcomes. Those are batched by default, so the orch learns of new tasks only at the flush. That is consistent, but the decisions never say so.

Tool calls: none.
