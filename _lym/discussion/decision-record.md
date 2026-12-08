## Goal

```markdown
## What was seen (2026-12-08)

The hub's two repositories have grown for months with almost no compaction:

- weft (`loomyard-weft/.git`): about 868k objects in 16 packs, 309 MB packed plus 76 MB loose,
  and 1 933 local `refs/tags/archive/*` tags, one set per torn-down task since 2026-09-30.
- warp (`loomyard/.git`): about 97k objects in 12 packs, 116 MB.

lym sets `gc.auto=0` and `maintenance.auto=false` on its repositories and runs its own foreground `git gc --auto`
in `internal/fabricengine/housekeeping.go`.
That step is skipped whenever another worktree of the hub has a live session, which is nearly always, so it almost never runs.
Every archive tag keeps its task's objects reachable, so even a gc that ran would free little.

## What was decided (operator, 2026-12-08)

Local archive tags are kept for 30 days.
The archive tags stay on origin, where teardown already pushes them, so an older task's tips can still be fetched back.

## Idea

- Housekeeping deletes local `archive/*` tags older than the retention, 30 days by default, read from the tag's own date;
  it never deletes one on origin, and never one whose push to origin is not confirmed.
- Housekeeping compacts even while other sessions are live, using only steps safe under concurrent git work:
  a geometric repack that deletes no object (`git repack -d --geometric=2 --write-midx` or the equal `git maintenance` task),
  so packs stay few without waiting for an idle hub.
  The step that prunes unreachable objects (`gc --prune`) still runs only when no other session is live.
- It runs at most once per repository per day, recorded under the hub's `.lym`, so no landing waits on it.
- The first run after landing compacts weft and warp; report the counts and sizes before and after in the change description.
- A test covers the retention cut, a tag younger than the retention kept, and a repack that leaves every reachable object readable.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F11 (class design, severity BLOCKING, open in rounds 2)
  - F13 (class decision, severity LOW, open in rounds 2)
  - F14 (class decision, severity LOW, open in rounds 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-6c90cf -->
- Ruled by arbiter on 2026-12-08, on finding F2, at round 1 at Code-Bouncer of run git-repo-compaction: Accept that run reports cover only the local archive-tag retention window; the fixer adds a sentence saying so to internal/reportengine/doc.go's run-unit section and rewrites PATTERN-pair-remote's \`lym report landed\` sentence to match.
  Follow-up work outside the run, filed as the board note git-repo-compact-followup-6c90cf (Read run reports from origin's archive tags).
<!-- /lym:ruling arbiter-r1-6c90cf -->

<!-- lym:ruling arbiter-r1-8dbf22 -->
- Ruled by arbiter on 2026-12-08, on finding F3, at round 1 at Code-Bouncer of run git-repo-compaction: Accept dating an archive tag by the committer time of the commit it names: a lightweight tag has no date of its own, reportengine dates a run the same way, and a tag is dropped only when origin holds it at the same commit; no fixer work.
<!-- /lym:ruling arbiter-r1-8dbf22 -->

<!-- lym:ruling arbiter-r1-06e775 -->
- Ruled by arbiter on 2026-12-08, on finding F4, at round 1 at Code-Bouncer of run git-repo-compaction: Accept the gap: the board entry places the first compaction after landing, so the after figures cannot be in the description before landing; they are recorded after the first daily compaction by the installed build.
  Follow-up work outside the run, filed as the board note git-repo-compact-followup-06e775 (Record the hub stores' figures after the first compaction).
<!-- /lym:ruling arbiter-r1-06e775 -->

<!-- lym:ruling arbiter-r2-237f92 -->
- Ruled by arbiter on 2026-12-08, on finding F13, at round 2 at Code-Bouncer of run git-repo-compaction: Keep the code as it is. Ruling arbiter-r1-8dbf22 holds: an archive tag is dated by the committer time of the commit it names, and no fixer work follows.
<!-- /lym:ruling arbiter-r2-237f92 -->

<!-- lym:ruling arbiter-r2-43b002 -->
- Ruled by arbiter on 2026-12-08, on finding F14, at round 2 at Code-Bouncer of run git-repo-compaction: Accept the gap. Ruling arbiter-r1-06e775 holds: the after figures are recorded after the installed build's first daily compaction, and the follow-up board note filed at round 1 carries that work.
<!-- /lym:ruling arbiter-r2-43b002 -->

<!-- lym:ruling parent-3d8165 -->
- Ruled by parent on 2026-12-08, on finding F13: Date an archive tag by the committer time of the commit it names (option a); lightweight tags carry no date of their own and the 30-day cut needs no more precision
<!-- /lym:ruling parent-3d8165 -->

<!-- lym:ruling parent-995327 -->
- Ruled by parent on 2026-12-08, on finding F14: No after figures in the description (option a); the orch measures the stores itself after the installed build's first compaction, per the operator's rule against after-measurement notes
<!-- /lym:ruling parent-995327 -->
