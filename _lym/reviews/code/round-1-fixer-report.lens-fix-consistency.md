```yaml
lens: fix-consistency
outcome: reported
```

no findings

Checked:
- `originTargets` is the only constructor of `OriginTargetFacts`, so no twin site is left behind. It initialises both maps, and the new `ChooseOriginTargets` skip reads the map by lookup, so a nil `UnreadMarkers` is safe.
- The core docs agree with each other: the `DetachedBranches` doc is narrowed to "no marker stands", the `UnreadMarkers` doc covers the unread case, and the `ChooseOriginTargets` doc states the left-out rule.
- The engine's `originTargets` doc matches its code. The Warn log text still says the branches are not judged, which stays true.
- The sibling "unreadable marker" statement in `internal/fabricengine/failedpush.go:189` is about verb directories, which this change doesn't touch.

No throwaway repositories created.

Tool calls (1 of 6):
1. `grep` for `OriginTargetFacts`, `DetachedBranches`, `UnreadMarkers` and marker-unreadable phrasing across `internal`. My context held no repo-wide search for other users and sibling docs.
