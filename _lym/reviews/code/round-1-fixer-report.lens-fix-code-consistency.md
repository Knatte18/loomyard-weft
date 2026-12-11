```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the F2 edit to `_lym/landing/summary.md`.

Findings whose set I left unchecked: none. F2 is a single site, not a set. I still searched for a twin of the old "resolves the slug once at its start" claim and found none. F1 is a `decision` finding and was not fixed.

no findings

Outside scope: the comment at `internal/orchcli/watch.go:310` says a watcher that finds another one running needs no worktree list. On a hub with a shortname, `orchAgentName` (`watch.go:277`) reaches `beamSlug` and `PrimeName` before `Run`, so such a watcher reads it anyway. The fix did not touch that comment.

Tool calls:
- One `grep` over `internal`, `contracts`, `docs` and the summary for slug-read and relaunch statements: my context did not show whether another doc repeats the old claim.
