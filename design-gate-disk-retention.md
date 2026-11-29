# Gate run logs and the Go build cache get a retention bound

`gate-disk-retention` · Task · enhancement, gate, cleanup · draft

Depends on: [`gate-run-hygiene`](design-gate-run-hygiene.md)

## From note `gate-runs-retention`

### Seen (2026-11-29, Neve)

`_bolt/.lym/gate/runs` held 13 GB of per-tier run logs and envelopes, the oldest from 2026-11-15.
`lym cleanup` lists no segment for them, so nothing ever removes them.

### Idea

Give gate run files a retention bound like the trace logs' and add them to `lym cleanup`'s `logs` segment,
keeping what `lym gate report` needs for its window.

## From note `go-build-cache-bound`

### Seen (2026-11-29, Neve)

`~/.cache/go-build` held 298 GB; 134 GB of it was written or used in the last 24 hours.
Go trims only entries unused for five days, so with many worktrees building at once the cache can reach several hundred GB.
The orch removed entries unused for a day by hand (`find ~/.cache/go-build -type f -mmin +1440 -delete`), which freed 170 GB.

### Idea

Find why the gates write so much new cache per day, such as per-worktree paths, flags or env that defeat sharing between worktrees,
and add a bounded trim of the cache to `lym cleanup` or to the dobby, for entries unused past a set age.

