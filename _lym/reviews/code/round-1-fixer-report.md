---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: The proposed group wording "every role that picks an entry's recipe, profile or bundle" excludes board-tidy, which the same diff gives the skill and which picks none of those, so the line says "every role that works on the board's entries".
  - id: F2
    disposition: fixed-differently
    reason: The `depends_on` line went after the paragraph's last line (`The route admits a drop of an own-entry step only...`), not after line 105, because line 105 sits mid-paragraph and would split the no-parent sentences from the drop route they continue.
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

## Changes

- F1, `docs/overview.md`: the sentence on sessions that follow `board-policy` names the group, every role that works on the board's entries, the orch among them, and the board agent the prime's button opens. First committed as proposed, then reworded after a self-check finding.
- F2, `contracts/stencils/darn/darn-template-write.md`: the `depends_on` line moved from before `When the board entry or the decision record asks for such a step` to the end of that paragraph. Wording unchanged.
- F3, `_lym/landing/summary.md`: `**Blast radius:**` is `agents`; `lym loom validate-description` answers ok. The file sits under `_lym`, so it is not committed.
- F4, `internal/shuttleparity/seats_test.go`: the `addSkills` doc comment opens `makes each skill of names resolve for both engines.` and scopes the `<plugin>:<name>` form to plugin skills. `go vet ./internal/shuttleparity` and `lym loom lint-comments` pass. No test was added or changed, so no red-check applies.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal, LOW, F1 wording leaves board-tidy outside "picks a recipe, profile or bundle": fixed with the wording above.
- fix-proposal, LOW, the `agents` blast radius drops the stencils: not changed, since the validator accepts `agents` and the review proposed that word to cover both the stencils and the role skill lists.
- fix-proposal, F2 placement: no finding, agrees with the `fixed-differently` entry.
- fix-proposal, F4: no finding.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
