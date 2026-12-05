```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1 and F2 change set.

no findings

- The three reworded sites (the `State.RestAfterAbort` doc, the package doc bullet in `internal/orchengine/doc.go` and the `tickIdle` comment) now make the same claim.
- The `tickCompacting` doc (`watcher_compact.go:164-168`) and the first line of the `RestAfterAbort` doc agree with it.
- The search found no remaining twin of the old "rests with no turn running" wording.
- The new test row and the at-sending-time assertion agree with the `turnEndAfterSending` doc: the turn end's second must be after the sending second.

Tool calls (1 of 6):
- Grep for the old "rest" wording and `RestAfterAbort` across `internal/orchengine`, `internal/orchcli`, `docs`, `manual` and `_lym/landing`: my context held only a Go and markdown search without the `rest_after_abort` and "at rest" variants.

I created no throwaway repository.
