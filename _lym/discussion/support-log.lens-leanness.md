```yaml
lens: leanness
outcome: reported
```

Lens: leanness. I'm looking for content in the decision record to move or cut, applying completeness-before-leanness first.

Findings:

1. LOW — `## Notes for the plan writer`: both bullets are fine as hints. The second one ("the two sites D4 extends") repeats D4's own text, which already names `carryMovedRunSettings` and `configsync`'s block move. Cut that bullet, or keep only the file path.
   Evidence: D4 says "`hubreconcile`'s walk carries it into every board entry's `run_settings`… through `configsync`'s block move."

2. LOW — D2 Rationale: the clause "and refusing the old names would stop every lym until each layer is moved by hand" argues against a rejected alternative. The same alternative is already in the support log's Rejected alternatives. Cut it from D2 and keep the first half, which says why the in-module table can't serve.
   Evidence: the compaction rule says `## Decisions` carries Decision + Rationale only, and rejected alternatives go to the support log.

3. LOW — D4 Rationale: "No live entry holds … run settings today, but an entry made by an older build can" is said again in `## Open risks`, bullet 2. Say it once. The Open risks bullet is the better home, or drop that bullet, since D4 settles it.
   Evidence: Open risks: "the board read on 2026-12-02 found none live. D4 still carries any such value an older build writes."

4. MEDIUM — `## Open risks`, bullet 3 (`lean-jacquard` cites `internal/loomengine/tapestry.yaml`): this is a stale path in another board note's prose, not a risk to this design. The plan writer can't act on it. Cut it, or turn it into a D6 line saying the run updates that note's path, since a decision may write another entry.
   Evidence: D6 covers prose renames but not board notes. As written, the bullet is neither a parent question nor a plan input.

5. LOW — Constraints, "The hub's tuned values today…": this is a dated snapshot of hub state, and it goes stale. The acceptance test builds its own fixture, so the plan doesn't need the values. The version-skew bullet above it already names the same two values as examples. Cut this bullet; the support log's Turn 1 already records the research.
   Evidence: it duplicates "(today `plan.max_bounces: 2` and `discussion.reviewer_fan`)" in the bullet before it.

6. LOW — `## Auto-mode assumptions` restates the picks already made in D1, D3, D5 and Scope, all of which are also in the question ledger. The section is required, so keep it, but the bullets could just point to the decision ids instead of restating them. Emphasis only.

7. LOW — Scope "Out", the `loom.raddle`/`review`/`code` bullet, carries its own reason ("Raddle is its own recipe… serve several recipes"). That reason is fine to keep, since the plan writer needs the boundary. No change; noted only to confirm it passes the completeness test.

Other note, outside my lens: the parent spawned only this one fork. The procedure requires every lens (interactions, existing-paths, bound-breaker, walkthrough, board-scope, leanness) spawned in one message.

Tool calls: none beyond my context.
