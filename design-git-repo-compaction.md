# Compact the hub repositories: prune old local archive tags and repack under live sessions

`git-repo-compaction` · Task · enhancement, fabric · running · Code-Burler-Review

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
