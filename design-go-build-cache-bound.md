# The Go build cache grows by about 130 GB a day under the gates

`go-build-cache-bound` · Note · enhancement, gate, cleanup

## Seen (2026-11-29, Neve)

`~/.cache/go-build` held 298 GB; 134 GB of it was written or used in the last 24 hours.
Go trims only entries unused for five days, so with many worktrees building at once the cache can reach several hundred GB.
The orch removed entries unused for a day by hand (`find ~/.cache/go-build -type f -mmin +1440 -delete`), which freed 170 GB.

## Idea

Find why the gates write so much new cache per day, such as per-worktree paths, flags or env that defeat sharing between worktrees,
and add a bounded trim of the cache to `lym cleanup` or to the dobby, for entries unused past a set age.
