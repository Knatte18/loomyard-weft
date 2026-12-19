```yaml
lens: fix-consistency
outcome: reported
```

fix-consistency lens: checking that the changed decision-record text agrees with its siblings, criteria and cross-references.

**MEDIUM: D2's Bound still hands Plan the no-decision judgement**
- Changed text: the D2 `internal/loomcli` verdicts, which end "No `loomcli` rule moves, so D2 changes no `loomcli` production code."
- The twin left unchanged is D2's Bound at `decision-record.md:83`: "Bound: a candidate whose move would change behaviour, or that a flow's assertions show is no decision, keeps its code, and its tests only fold."
- F1's fix asked to drop that clause and keep the Bound only for a move that would change behaviour. The clause still lets the plan re-judge whether a candidate is a decision, which the new verdicts settle.

**LOW: two lines still say D2 adds rules to `internal/loomcore`**
- Changed text: Scope Out now says "D2 finds no `loomcli` rule that moves into it", and the Scope In bullet that made `internal/loomcore` the home of moved rules is gone.
- Stale twin 1: the Constraints line at `decision-record.md:223` still reads "`PATTERN-leaf-packages`: a rule D2 adds to `internal/loomcore` imports only the standard library and does no I/O." No rule is added any more. The pre-bootstrap verdict now cites the pattern for a different reason, which is that it keeps `shedverbs` out of `loomcore`.
- Stale twin 2: the support log's question ledger, Q5, reads "`internal/loomcore` in scope as the home of moved rules". Q2 reads "`loomcli` leftovers into `loomcore`". Both now contradict the record.

**LOW: the support log has no entry for this round**
- Changed text: the whole round's change set.
- The support log, which is on the fixer's write surface, still shows "## Review rounds" followed by "_No rounds yet._". Nothing in it records round 1's findings or the verdicts that replaced the deferred research.

**LOW: D4's fold rule says every single-case flow goes one of two ways, but `stencilpins` takes neither**
- Changed text: the new `stencilpins` sentences in D4's `internal/loomcli` `tier1` bullet.
- The sentence before them in the same bullet still reads "each single-case `tier1` flow folds into the family whose hub shape it shares, or goes where D2 moved its rule". `stencilpins` is still in that list of single-case flows, yet it does neither: its case becomes a step of the flow that takes the `smoke_prebootstrap` steps. Only the new sentences contradict that rule. The `lintfamily` exception, by contrast, is stated as one.

Tool calls:
- Read `support-log.md` lines 30–72, because my context held only its first 30 lines (the ledger and the review-rounds section). In the same call I grepped the record for `Bound` and `PATTERN-leaf` to get the current line numbers after the fixer's edits.

I created no throwaway repositories.
