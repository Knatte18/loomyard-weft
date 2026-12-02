```yaml
lens: fix-consistency
outcome: reported
```

No findings from the fix-consistency lens.

- **Stale "no run going" wording:** I grepped for it across the repo. Every remaining hit describes start order, which this change doesn't alter, so each stays correct. Those are `starts.go:111` and `:181`, `dobbyengine/doc.go:108`, `docs/overview.md:903`, `SKILL.md:200` and `boardengine/task.go:308`.
- **Dry-notice wording:** all of these now agree on "dry regardless of a run going". They are the `noticeDryLanes` doc comment, `doc.go:112-113`, `docs/overview.md:904`, the notice text, and the `TestStartReady_DryFastLane` constant and doc comment.
- **`noticeDryLanes` signature:** the one call site is updated, and `projectOf` is still used in the start loop.

I created no throwaway repositories.

Tool calls (2 of 6):
1. `grep -rn` for dry-notice and "no run going" wording across `.go`, `.md` and `.yaml` files. My context lacked a repo-wide view of twin sites.
2. `Read` of `starts.go` lines 304-311, to confirm the `noticeDryLanes` doc comment's edited text, since the earlier edit in my context had partly failed.
