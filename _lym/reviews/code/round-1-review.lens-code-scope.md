```yaml
lens: code-scope
outcome: reported
```

**code-scope lens:** I traced each change in the diff to the board entry's goal points. The amended entry is a decision record alone with no `Added after Discussion` entries, so the answer key is the two goal points under `## Goal`.

**Goal points**
- **G1:** Tier1 tests get a creel delivery backed by a real reed or by the recorded tmux kit, so a strand is known because reed holds it.
  - Built by C1 and C2.
- **G2:** `startNoticeOrch` and its callers move onto that delivery.
  - Built by C3.

**Changes and what they trace to**
- **C1:** traces to G1.
  - The `tmuxrec` `{session}` placeholder: the `sessionPlaceholder` binding in `newSession`, the hand-edited `testdata/*.json` and the `tmuxrec.go` package doc.
  - `tmuxrec.PlayOutside`, which hands back a replay a reed of any worktree can use.
- **C2:** traces to G1.
  - `creelcli.NewHubDelivery(hubPath, outside)` is exported, and `newHubDelivery` and `wireShuttle` take an outside and build reed with `reedengine.NewOver`.
  - The production callers in `cli.go` `serveDaemon` and `goclient.go` `HubStrands` change with it.
  - Forced by C2: the in-package test callers in `delivery_test.go`, `smoke_helpers_test.go` and `smoke_llm_test.go`.
- **C3:** traces to G2.
  - `startNoticeOrch` in `loomcli/notifystamp_integration_test.go` and in `battencli/noticestamp_integration_test.go` now writes strands through `reedengine.SaveState` and runs the daemon over `NewHubDelivery` with `PlayOutside`.
  - Its callers are reached: `notifystamp_integration_test.go:132,207`, `prreview_mail_integration_test.go:72` and `battencli/noticestamp_integration_test.go:125`.
  - Forced by C3: the loomcli helper's signature change (strand names in, nothing returned), since no fake delivery is left to return.
- **C4:** forced by C3. The `docs/research/no-fake-other-modules/loom-landing.md` row records the replacement, which C3 made stale.
- **C5:** forced by C2. The `creelcli/doc.go` paragraph documents the newly exported constructor.
- **C6:** forced by C3. The file-header comments of the two notice test files and of `prreview_mail_integration_test.go` describe the new delivery.
- **C7:** forced by C1, C2 and C3. Commit `da358fdc2` only re-breaks doc comments that those commits added, in the four files they touched.

**Not touched, and correctly so:** `orchcli`, `beamcli`, `reedcli` and `dobbyengine` still use `creelfake.Delivery`, but none of them calls `startNoticeOrch`. G2 names only that helper and its callers, so leaving them is not missing scope.

**Findings:** none.
- Every change traces to G1 or G2, or is forced by a change that does.
- Both goal points are built.
- No commit in the range carries a `Pattern-Departure:` trailer, and none was needed.

Tool calls:
- `git show --stat da358fdc2` and `git log` trailers over the range: my context had that commit's subject but not the files it touched, nor the range's trailers.
