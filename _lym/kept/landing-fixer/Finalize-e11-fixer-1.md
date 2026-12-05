verdict: fixed

## Parent changes

## Fixes

- c47f109e8 — `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: `internal/boardengine/store.go` was 1299 lines, past its ratchet entry of 1298, after the branch's recipe-name carry-over on load added a line; dropped a blank line in `Upsert`, changing no behaviour.
- 9290ac585 — `TestArea` and its 15 failing subtests: since main's `area.enabled` switch (bc2cee2e2), a hub whose switch is on and that has no area file refuses to boot, so `AHubRunningOutsideItsAreaNeedsAStop` failed at `reed up` after removing the area file, and every later subtest failed with the file still gone. The subtest now turns the switch off from a pane before stopping the area (a host verb over an area hub refuses), runs the hub on the host, and turns the switch on again before checking that `area start` refuses; the test's meaning is kept. `lym gate test --tier 2 ./internal/areacli` passes, with all 28 `TestArea` subtests run and passed.
