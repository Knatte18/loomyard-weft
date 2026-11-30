```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens, checking that each set-based finding's fix covers every member.

**Findings I left unchecked:** none of the set-based ones. I checked F1, F3, F5, F10, F13, F14, F15 and F16–F18 by search or against inherited context. F2 and F8 are `decision` findings and out of scope.

**Finding 1**
- **Severity:** LOW
- **Changed text:** `TestWindowWatch` and `TestWatchWindowVerb_LogsAHubThatCannotBeRetiled` in `internal/reedcli/placewindowchild_integration_test.go` (the F16 fix).
- **Summary:** one of the two wirings F16 names is still untested: `place-window` starting the watch through `WhenPlaced`.
- **Evidence:** F16's summary reads "neither the verb resolving the prime and the retile flow nor place-window starting the watch through WhenPlaced". `TestWindowWatch` calls `kwinplace.SpawnWatch` directly. No test reaches `request.WhenPlaced = func(desktop string) { watchPlacedWindow(location, window, desktop) }` or `watchPlacedWindow` in `placewindowchild.go`. A wrong field mapping into `WindowWatch` there would pass every test. Reaching it needs a stand-in KWin that completes a placement, or a seam, so the fixer-report should state this part as uncovered.

No other set member is missing:
- **Role lists (F10, F15):** `end.go`, its `EndSubject` doc and both places in `runproc/doc.go` include the watch. `PATTERN-child-processes` gives only examples of hub processes, not a list that needs the new role.
- **Busy script lock (F3):** `worthRetrying` covers `Query`, `Apply` and `CreateDesktops`, in both `Place` and `RegridAfterClose`.
- **Old caps and "full desktop" statements (F1, F5):** my searches found no stale member.
- **Verb descriptions (F14):** `reedcli/doc.go`'s `watch-window` paragraph still holds.

**Tool calls (4):**
1. Grep for hub-role lists: my context lacked the repo-wide places that list hub roles.
2. Grep of docs, `reedcli/doc.go` and `desktophook` for tiling and verb statements: my context lacked these files.
3. Grep for statements of the changed behaviour (full desktop, retry, no grid): my context lacked a repo-wide search for the new wording's twins.
4. Read `internal/reedcli/doc.go` lines 22–36: my context had only the grep hits.
