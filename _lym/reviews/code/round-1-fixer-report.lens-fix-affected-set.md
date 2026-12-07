```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the round-1 fix change set.

Unchecked findings: none of the set-premise findings (F1, F2, F3, F4, F9, F10). F7 and F8 are single sites, and F5 and F6 are decision-class.

No findings.

- F1: the only session-creating path is `spawnSession` inside `ensureServerAndSessionLocked`, and it reaches `touchDiscoverSignal` (`internal/reedengine/lifecycle.go:530`, `:571`).
- F2 and F9: the search for the two directory options and the orch-toggle wording found no stale site, and no integration or smoke test references either option.
- F3: both `roster.enter` sites go through the waking `enter`.
- F4: the new table covers all three levels.
- F10: the two callers already in context (`barpush.go`, `orchroute/runpost.go`) both fit the new wording.

Tool calls:
1. Searched for session-creating sites; my context lacked the full set of boot paths.
2. Searched for the directory options and orch-toggle wording; my context held only some of the sites.
3. Searched for `AutonomyQuietly` and per-poll wording, and diffed the removed `want` lines from the tests; my context lacked the dropped assertions.
4. Searched the integration and smoke tests for the two options; my context had not shown them.

No throwaway repositories created.
