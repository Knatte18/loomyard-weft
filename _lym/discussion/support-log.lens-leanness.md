```yaml
lens: leanness
outcome: reported
```

Task: a leanness-lens review of the decision record and support log, looking for content to move or cut.

1. MEDIUM — D2 Rationale: the record argues against a rejected alternative.
   The sentence "A Go overlap count would refuse the chains this task exists for, whose parts touch the same packages by design" argues against an option that was not chosen.
   The compaction rule says Decisions carry Decision and Rationale only, and that rejected alternatives go to the support log.
   The support log's Rejected alternatives already holds the same point, so cut the sentence from D2.
   Nothing the plan writer needs is lost, because D2's decision already says the estimate is an agent session.

2. LOW — D1 Rationale: a rejected alternative is implied.
   The phrase "without reading another run's files" argues against reading A's `approved: true` flag, which the support log already rejects.
   Trim it to the positive reason: the board status is on every machine, and the recipe's row order gives "past plan approval".

3. LOW — Open risks, second bullet, repeats D1's Bound.
   That bullet, a dependency sent back past plan approval, restates D1's Bound and D5's re-align almost word for word.
   Say it once: keep it in D1's Bound and drop the risk line, or keep the risk and cut the restatement from D1.

4. LOW — Auto-mode assumptions: the default is stated three times.
   "`beam.plan_ahead` defaults to `true`" appears in D1, in Auto-mode assumptions and in the ledger's Q10.
   The section is required, but its bullets could be one-line pointers ("D1 default on; D2 agent estimate; …") instead of restated rules.
   The other four bullets also repeat their decisions' content.

5. LOW — Constraints: two Fact lines repeat what D2 and D4 already state.
   - The "Fact (`contracts/specs/loom-plan-spec.md`)" line repeats D4's Rationale ("without the exemption every such card fails `path-missing`").
   - The "Fact (`internal/loomcli/peers.go`)" line only justifies D2's choice of fabric over peers, which is deliberation the support log already holds.
   - Keep the plan-spec evidence in one place, either D4 or Constraints, and move the peers fact to the support log.
     D2's decision itself already binds the read path, so nothing is lost.

6. LOW — Constraints: several PATTERN lines restate a decision's own Bound.
   "PATTERN-owner-machine: start, resume and the merge run only on B's owner machine" duplicates D6's Bound, which already cites PATTERN-owner-machine.
   PATTERN-dobby-runs duplicates D6's resume bullet.
   Either the decision or the Constraint should carry each, not both.

7. LOW — Scope, In scope: the list mirrors the Decisions one-to-one.
   Each bullet restates a decision title, D1 through D10.
   The section's value is the boundary, so Out of scope carries the information.
   The In scope list could shrink to "D1–D10", or be cut to what no decision names.

8. MEDIUM, outside this lens — Acceptance criteria D4: the tier is left open.
   "Tier0 or tier1" leaves the test's tier for the reviewer to infer, against the rule that each test's intent and tier is named.
   Pick one.
   The gate's on-disk `path-missing` check suggests tier0 with a temp tree, and tier1 only if quarry resolve is exercised.

9. MEDIUM, outside this lens — Support log Turn 1: a question for the parent is kept out of the record.
   The note that the body's "Not for now" bullet is read as the reason for a motif-only run, not a cut of scope, interprets doubt about what the task is for.
   Step 4 sends such doubt to the record's Open risks for the parent.
   It sits only in the support log, which the parent's review path reads, but the record is silent.
   Either move it into Open risks, naming the entry's bullet, or state that the motif recipe settles it.

No further tool calls made.
