```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix set agrees with its siblings, callers and docs, and rerun the searches behind the findings that name a set.

**Findings left unchecked:** none. I reran the searches for F3 (where the placeholders and git common dirs are named), F5 (where docs say the run's parent is told), F10 (the switched-account log lines) and F4 (the reed docs on `RelaunchStrand` and `Warning`).

**LOW: the orch-side twin of the `TentingChanged` contract was not updated (F1)**
- **Changed text:** `internal/shuttleengine/tentingrestart.go` `TentingChanged` doc now says "a refusal is returned as the error, so nothing is stopped for a restart tenter would refuse".
- **What's stale:** three places the orch watcher depends on still describe only the comparison:
  - the interface doc at `internal/orchengine/watcher.go:112-114`
  - `internal/orchcli/session.go:125`
  - the paragraph at `internal/orchengine/doc.go:259-261`
- **Why it matters:** the watcher holding the restart now depends on getting that error, and no orch-side doc says so.

**LOW: the summary's opening still says the parent is always told (F5)**
- **Changed text:** `docs/overview.md:755` and `template.yaml` now say "tells the run's parent where the launching program sends it notices".
- **What's stale:** `_lym/landing/summary.md` line 5, which the fix left as it was, still reads "reported in the log, to the run's parent and on the strand's status bar button".
- **Why it matters:** that is the unqualified claim F5 corrected elsewhere. The summary's own "Missing layers" bullet qualifies it, so the summary now disagrees with itself.

**LOW: reed docs still say only the spawner sets the warning (F4)**
- **Changed text:** `internal/reedengine/hold.go` `RelaunchStrand` now replaces the strand's `Warning` from the relaunch spec.
- **What's stale:** `internal/reedengine/doc.go:169` ("@lym_warn holds the warning a strand's spawner set") and `internal/reedengine/state.go:56` ("Warning is a short note its spawner set").
- **Why it matters:** a relaunch now overwrites the warning too, and neither line says so.

Throwaway repositories created: none.

Tool calls:
1. Grepped docs and code for the placeholder and git-common-dir names, the "tells the run's parent" wording, and reed's `RelaunchStrand` docs. Reruns F3's and F5's searches across files my context did not hold.
2. Read `reedengine/doc.go:84-96`, grepped `@lym_warn` and `Warning` in it, and grepped the old refusal and log strings. Checks F4's reed docs and F10's and F11's remaining strings.
3. Read `orchcli/session.go:120-128`, `orchengine/watcher.go:108-115` and `summary.md:1-8`. These are the orch-side twins of the `TentingChanged` contract and the summary's opening, which my context did not hold.
