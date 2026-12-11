```yaml
lens: leanness
outcome: reported
```

Task: a leanness review of the decision record and support log, looking for content to move or cut.

**Findings**

1. MEDIUM — `## Constraints`, the event-file churn bullet ("The loose growth comes from the event file… The squash does not change that churn") and the plain-reads timing bullet (`git status` 8 ms, rev-list 27 ms, the log at 0.47 s, the 36,321 `board sync` count).
   - Neither one limits what the plan writer builds. Both answer the entry's measure-first question, which is deliberation.
   - Completeness test: Scope's Out list already carries the one requirement here, that the event file's storage stays as it is. Nothing is lost if these move.
   - Fix: move both bullets to the support log's Turn 3.

2. MEDIUM — the Rationale of `### D1`, and the first two Constraints bullets.
   - D1's Rationale repeats the figures from the Constraints bullets (45,527 commits, 104.5 of 302.8 MiB, the refs that reach old commits). The figure is stated twice.
   - Its last sentence, from "Rewriting it would hand every live pair's pusher…", argues against a rejected alternative. The support log's `## Rejected alternatives` already holds that argument, and the spec bars rejected alternatives in Decisions.
   - Fix: point D1's Rationale at Constraints and drop the pair-pusher sentence.

3. MEDIUM — the Rationale of `### D3`, the sentence "where 1,000 `git commit-tree` calls took 5.0 s".
   - This compares the decision with a rejected alternative, and the support log already holds the comparison.
   - The 1,000-call figure also appears in the Constraints rebuild-speed bullet.
   - Fix: keep the fast-import figure only, and drop the `commit-tree` figure from both places.

4. LOW — the Rationale of `### D7`.
   - It argues against `--prune=now`, an alternative the record does not choose. The support log's Rejected alternatives repeats the argument.
   - The requirement worth keeping is "runs no `gc --prune=now`", and the decision text already says it.
   - Fix: cut the Rationale to its last sentence, that housekeeping owns compaction.

5. LOW — the last bullet of `## Notes for the plan writer`.
   - "The ended-set walk needs no change, per Constraints" repeats the Constraints bullet ("The record keeps this behaviour and adds no tombstone").
   - Fix: drop it.

6. LOW — the Notes bullet on the push ledger, and step 6 of `### D5`.
   - "may hold Bolt tips; D5's step 6 is about those" is a fact the writer chose not to settle.
   - It is either a requirement, in which case D5 step 6 already states it, or an unverified hedge.
   - Fix: drop the Notes bullet, since D5 carries the requirement.

7. LOW — `## Auto-mode assumptions`.
   - It restates D1, D4, D2 and D7 word for word.
   - The spec requires the section, so keep it. Each line could name the pick in a few words and point at its decision instead of restating it.

8. LOW — the Constraints bullet on the ended-set walk.
   - The bullet is long: it covers the mechanism, the effect after a fold and the orphan-sweep cleanup.
   - The plan writer needs the bound: the walk is unchanged, and a pruned old run reads as not ended, which the orphan sweep cleans up.
   - Fix: the sentence on how the walk works could move to the support log's Turn 2.

9. LOW, outside leanness — the `fabric.bolt_squash` token.
   - It is marked ` (new)` only at its first use in D4. It appears unmarked in D4's heading, the Acceptance criteria and the PATTERN changes.
   - The citation check may parse it as the qualified symbol `pkg.Member` and report it missing.
   - The same risk applies to `gc.pruneExpire` in D7.

No tool calls made.
