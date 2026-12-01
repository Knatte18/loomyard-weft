```yaml
lens: code-scope
outcome: reported
```

Task: trace every change in the diff to the decision that asks for it (code-scope lens).

**Decisions (amended board entry, `## Goal`, plus the added entry)**
- G1 — The closed-scope brief names the bug-entry exception: `answerRoute`, the jacquard `scope_closed` comment, and a test row.
- G2 — A hard-cap round under `full` with an open BLOCKING finding is classed `settle: operator` and reaches the operator at once as a severe halt. The notice names the operator's ways forward and never an accept the orch cannot run.
- G3 — A refused `--in-scope` writes no circling decision.
- G4 — A failed arbiter spawn is reported to the parent at once.
- A1 — Added after Discussion (parent, 2026-12-01): G3 gets no code change, and the change description names the tests that pin it. G4 is narrowed to one line in the driver's hand-back after an arbiter call error, telling the parent the arbiter did not judge the stop and why, sent with the relayed notice.

**Changes, each mapped to its decision**
- C1 — `answerRoute` closed-scope rewrite with the `gateslot` titles and `--by parent` route, plus the doc comment and the edited assertions in `bouncer_decision_test.go` (both rows) → G1.
- C2 — `scope_closed` comment in `jacquard-recipe.yaml` → G1. The same comment in `darn-recipe.yaml` and `sampler-recipe.yaml` → forced by G1: the identical stale text describes the same Bouncer setting.
- C3 — Bouncer operator-only mark → G2. This covers:
  - `awaitsOperator` and `operatorSettles`;
  - the `escalateRecording` re-read of the header, with its `unreadableRecord` helper;
  - the new parameters of `renderEscalation`, `noticeWayForward` and `escalationReason`;
  - the `awaits_operator` header key, `escalationState.awaitsOperator` and `EscalationFacts.AwaitsOperator`;
  - the `autonomyKeyName` var, the `BouncerConfig.FullAutonomy` and `doc.go` comments, and the tests in `bouncer_escalation_test.go` and `escalationfacts_test.go`.
- C4 — Driver acting on the mark → G2. This covers:
  - `ArbiterSeam.AwaitsOperator` and the `loomArbiterSeam` wiring;
  - the `facts()` read at `LevelFull`, `driveFacts.AwaitsOperator`, the `decideDrive` relay-hand-back case and the `classOf` → `ClassOperatorStep` case;
  - the `sheddriver/doc.go` bullet, the `stopclass` comment, and the rows in `driverules_test.go` and `stopidentity_test.go`.
- C5 — `ensureTracked` keeping a recorded operator-step class → forced by C4. A restarted driver at the same open stop must not reclassify a class it can no longer derive without facts.
- C6 — `arbitrate` sends a `Question` beside the relayed notice, with the `arbitrate` doc comment, the `sheddriver/doc.go` lines and the `drive_test.go` row → G4 as narrowed by A1.
- C7 — Commit `a83ca6b53` (comment line breaks) → forced: it reflows comments the traced commits added.
- G3 → no change in the diff, as A1 directs. `_lym/landing/summary.md` names `TestRecordInScopeContinue` and the `TestCirclingVerb_Refusals` in-scope rows.

**Changes per decision**
- G1: C1, C2
- G2: C3, C4, C5
- G3: none, which A1 asks for; the change description carries it
- G4 / A1: C6
- A1's G3 half: the summary's design-decision paragraph

**Findings:** none. Every change traces to a decision or is forced by one, and every decision is built as the amended record asks. Whether the G2 brief still offers accept through the capped decide fragment is a correctness and consistency question for the handler and the affected-set lens, not a missing change.

Tool calls: none. Created no throwaway repositories.
