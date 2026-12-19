```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's Goal points.

**Decisions** (Goal points of the board entry; the record has no `Added after Discussion` entries)
- G1: the answerer's verdict gets a third value, `decide`, carrying a title, decision, rationale and the record lines it rests on.
- G2: lym, not the answerer, records it with `lym loom decision add &lt;slug&gt; --by answerer` and posts the answer to the asker, so the answerer's launch stays read-only.
- G3: `decide` only when the decision follows from the entry or record: it resolves a contradiction toward the Question or Goal, or it records a `No test seam` whose reason was confirmed in the diff.
- G4: the answerer still escalates a design choice, a scope widening, a view across runs or machines, an operator-only step and doubt, as now.
- G5: the orch gets one line per recorded decision in the relay report batch, never a wake.
- G6 (Not in scope): arbiter rules and the red-first gate stay unchanged.

**Per change**
- C1 `internal/relayengine/answerer.go`: the `answererDecide` constant, the new verdict fields, the `readAnswererVerdict` check for `decide`, and the new `settleAnswerer` case. Traces to G1 and G2.
- C2 `internal/relayengine/decision.go`: `recordDecision`, `addDecision` and `decisionAnswer`. Traces to G2. The batched hub event traces to G5.
- C3 the `answererEntry.Recorded` field. Forced by C2, so a retried settle does not record twice.
- C4 `internal/relayengine/usernote.go`: the rename of `boardEnvelope` to `verbEnvelope`. Forced by C2 reusing the type for a loom verb.
- C5 `internal/loomcli`: `decisionByAnswerer`, `answererCallerRefusal`, `relayOfOrch`, the `decisionCallerRefusal` switch and the widened `--by` check in `decisionVerb`. Traces to G2, since the verb must take the label.
- C6 `arbiterCallerRefusal` moved into `decisionlabels.go`. Forced by C5 under PATTERN-file-length: `decision.go` sits at its ratchet, as the change description says.
- C7 the help and doc text in `decisioncmd.go` and `loomcli/doc.go`. Forced by C5.
- C8 `autonomy-answerer.md`: the "When you settle a decision" section traces to G3. The `decide` keys trace to G1. The split "Record a decision yourself" bullet traces to G2. The closing "Any other decision you hand on" line traces to G4.
- C9 `autonomy-reply-answerer.md`: the line about a recorded decision. Forced by G2's answer to the asker.
- C10 `docs/overview.md`, `relayengine/doc.go` and `pattern/PATTERN-run-relay.md`. Forced docs for G2, G3 and G5.
- C11 `contracts/specs/loom-discussion-spec.md`: the red-first lift sentence now names the answerer's entry. Forced by G3. The gate code does not check `by`, so G6 holds: the gate is unchanged and only the spec text describing who lifts it is updated.
- C12 the tests in `decision_test.go` and `answerer_test.go`. Forced by C2 and C5.

**Per decision**
- G1: C1, C8
- G2: C2, C3, C5, C8, C9
- G3: C8, C10
- G4: C8. The existing hand-on list is unchanged, plus the "Any other decision you hand on" line.
- G5: C2, C10
- G6: kept. No gate or arbiter code is touched, and C11 is spec text only.

**Findings**
1. LOW · scope · `internal/loomcli/decision.go:869` (and `internal/loomcli/decisionlabels.go:254-270`)
   - Summary: `--by answerer` passes the verb's one shared `--by` and caller checks, so the label is also taken with `--from`, the PATTERN-change form (`--pattern-entry`/`--pattern-action`), `--amends-plan` and `--drops-create`.
   - Why it is out of scope: G2 asks only for the plain title/decision/rationale add. The relay itself only ever passes that form (`internal/relayengine/decision.go:53-54`). A relay-labelled PATTERN change or plan amendment after Discussion is a scope widening, and G4 says such a widening still goes to the orch.
   - Evidence: `decision.go:869` admits the label before any form-specific check. The `decisionVerb` doc at `decision.go:852-854` now says the relay "declares a change after Discussion".
   - Fix: refuse `decisionByAnswerer` combined with `--from`, `--pattern-*`, `--amends-plan` or `--drops-create`, and drop the relay from the `decision.go:854` sentence.
2. NIT · consistency · `contracts/stencils/autonomy/autonomy-answerer.md` (hand-on list, the "view across runs" bullet)
   - Summary: G4 lists "a view across runs or machines". The hand-on list names runs only, so a view across machines is never named as a case that escalates.
   - Mitigation: G4 says "as now", and the new section's "only when the decision follows from the entry or the record" plus "Any other decision you hand on" already send such a question to the orch.
   - Evidence: the answerer stencil text in context, the bullet "It needs a view across runs, such as a checkout of another commit…".

Nothing else in the diff lacks a trace to a Goal point or a forcing change.

Tool calls: none. Everything came from the inherited context.
