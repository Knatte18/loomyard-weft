```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change in the diff, find everything that reads or describes it, and report what the diff leaves wrong.

**Per change, the set found**

1. `newProductionHubDelivery` became exported `NewHubDelivery(hubPath, outside)`.
   - Callers `cli.go:1051` (serveDaemon) and `goclient.go:148` (HubStrands) are updated.
   - The two notice helpers are updated, and `creelcli/doc.go:65` describes it.
   - No other reference to the old name is left in code or docs. **Covered.**
2. `newHubDelivery` and `wireShuttle` gained an `outside` parameter.
   - All test callers pass `reedengine.Outside{}`: `delivery_test.go:202` and `:403`, `smoke_helpers_test.go:112`, `smoke_llm_test.go:39`, `:59` and `:145`. **Covered.**
3. Reed is now built with `reedengine.NewOver(..., outside)` instead of `reedengine.New`. `New` is `NewOver` with `Outside{}` (`reedengine/lock.go:112-114`), so production behaves as before. **Covered.**
4. The `{session}` placeholder:
   - The recorder binds it (`session.go:97`), the stored recordings were edited by hand, `PlaySession` binds it, and the `tmuxrec.go` package doc and `Session.Bindings` doc describe it. No `pr-session` is left under testdata.
   - Stdin and readings hold no occurrence: the one stdin is `session-paste.json:1247`, and the readings' strand names are `tr:pr-reviewer`.
   - `docs/overview.md:2116` still describes tmuxrec accurately.
   - The rule document `pattern/PATTERN-test-stand-ins.md:56-60` governs these files, and the diff breaks it: F1.
5. `PlayOutside` is new. Its callers are the two `startNoticeOrch` helpers. **Covered.**
6. `startNoticeOrch` (loomcli) changed signature and lost its return values. Its callers `notifystamp_integration_test.go:132` and `:207` and `prreview_mail_integration_test.go:72` are updated. The file headers of both packages' test files are updated. **Covered.**
7. The stand-in inventory row `loom-landing.md:33`: the diff rewrote it and left a stale file name, F2.
   - `mail-board.md`'s creelfake row lists none of the moved files, so it is unaffected.
   - `fabric-batten.md` has no creelfake row for `battencli/noticestamp_integration_test.go`. That gap existed before the diff and the diff does not force it.
8. The change description's list of other `creelfake.Delivery` users (orchcli, beamcli, reedcli, dobbyengine) matches the tree. orchcli has several files, beamcli has `dobbydeps` and `dobbynoticestamp`, reedcli has `oomnotice`, dobbyengine has `landnotice_creel`. The remaining `creelengine` and `creelcli/cli_test.go` uses are creel's own. **Covered.**
9. Commit messages: the range carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed apart from F1. No PATTERN changes are declared, so the "Declared PATTERN changes landed" check has nothing to check.

**Findings**

- **F1. BLOCKING, design.** Location: `internal/testkit/tmuxrec/testdata/*.json`. The four stored recordings were edited by hand (`pr-session` became `{session}`, including inside recorded `out` screen text) instead of being recorded again.
  - `pattern/PATTERN-test-stand-ins.md:56-58` says a recording's answers are "recorded from the real thing, never written by hand… it writes no new content into one".
  - `:60` says a recording names "the run or command that produced it". Each file's `source.command` and `date` (e.g. `session-not-started.json` source block, `recordCommand` at `recordings_realtmux_test.go:28`) now name a command that did not produce the file's content.
  - The contract test does not check the edit. `TestRecordings_RealTmux` compares only `Readings` (`recordings_realtmux_test.go:92`), never `Calls`, so the claim that the files equal what the recorder now writes is unverified.
  - No `Pattern-Departure:` trailer explains it.
  - Fix: write the recordings again through `lym gate test --tier 2 ./internal/testkit/tmuxrec -- -run TestRecordings_RealTmux -tmuxrec.write &lt;dir&gt;` and commit that output.
- **F2. LOW, consistency.** Location: `docs/research/no-fake-other-modules/loom-landing.md:33`. The row the diff rewrote still names `prreviewask_integration_test.go` in its Test files column.
  - That file no longer exists: it was deleted in 34e64ac2e and `internal/loomcli/` holds only `prreview_mail_integration_test.go`.
  - The added "Done for … `prreview_mail_integration_test.go`" text then contradicts the row's own file column.
  - Fix: replace `prreviewask_integration_test.go` with `prreview_mail_integration_test.go` in the column.

**Tool calls**

1. Grepped the tree for `newProductionHubDelivery`, `NewHubDelivery`, `PlayOutside`, `wireShuttle(` and `newHubDelivery(`. My context held only the diff's hunks, not every reference.
2. Grepped the markdown for `tmuxrec` and placeholder docs, and the code for "fake delivery", `creelfake.Delivery` and `startNoticeOrch`. This found docs and other users outside the manifest.
3. Grepped `docs/overview.md`'s tmuxrec mention and `fabric-batten.md`'s battencli and noticestamp rows. I needed to check whether these docs describe the changed behaviour.
4. Read `docs/overview.md:2110-2125` and `fabric-batten.md`'s creelfake rows. This was the exact text needed to judge them stale or not.
