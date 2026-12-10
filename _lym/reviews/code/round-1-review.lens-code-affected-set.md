```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each changed signature, output, file set or behaviour, I traced what calls, reads, asserts or describes it.

**Per change: the affected set, covered or not**

1. **`RenderOverview` output reshaped into an index** (`overview.go` `overviewText`, `overviewIntro`)
   - `heddlecli/cli_integration_test.go:253`: updated, covered.
   - `replayer_test.go:189-227`: updated at `:193`; the replay-override row compares against a fresh `RenderOverview`, so it holds.
   - `hubreconcile/ensure_integration_test.go:846-910`: covered through the `BoltFiles` loop.
   - `ensure_crossmodule_integration_test.go:82,202-207`: still asserts only `HEDDLE.md` is left unchanged after a failed render. It is not wrong (the file name is unchanged), so it stays covered.
   - `boltreplay_integration_test.go:147`: stats only the overview; covered.
   - `docs/research/loom/lym-state-map-2026-11-15.md:95`: a dated research report, exempt as a measurement snapshot.
   - Covered.
2. **`overviewPlaces` and `reachedTableRows` gained a `shown` parameter**
   - Callers are only `overview.go` and `targetviews.go`; the grep found no other caller in production or tests. Covered.
3. **`BoltFiles` replaces the paired `OverviewFileName`/`OrchPromptFileName` writers**
   - Writers: `heddlecli/verbs.go` `saveLocked`, `replayer.go` `Apply`/`Claims`, `hubreconcile/walk.go` snapshot (`:270-274`) and `renderHeddleFiles`.
   - Board sync stages with `git add -A` (`gitrepo.StageAllAndCommit`), so it picks up the new files with no list to update.
   - Restore: `snapshotFile` records nil for an absent file and `restoreConfig` removes it, so a new file the failed walk wrote is removed. The status-equality check at `ensure_integration_test.go:871` already catches a leftover untracked file.
   - The board replayer's `Claims` (`boardengine/replay.go:52,108-115`) matches only `README`/`project-*.md`, design files, records and raddle paths. The new upper-case names do not overlap, so no two replayers claim the same path.
   - `cmd/lym/main.go:360-363` comment updated.
   - Covered.
4. **`ORCH.md` intro now points to `SessionPromptsFileName`** (`orchprompt.go:24`)
   - `orchprompt_test.go` asserts no `OverviewFileName` in the intro (the grep shows none). Covered.
5. **New exported constants and the `claudePromptTarget`/`codexPromptTarget` constants**
   - The literals `"claude-prompt"` and `"codex-prompt"` remain in test files only (`render_test.go`, `store_test.go`, `orchcli/rules_test.go`, `cmd/lym/passagereader_test.go`, `shuttleparity/seats_test.go`). Those are fixture data in other packages or external tests, so it is not a constants-rule breach in the diff's lines. Covered.
6. **Docs and help describing the file set**
   - Updated: `heddlecli/cli.go:76-83`, `heddlecli/doc.go:35`, `heddlecli/verbs.go:350,488`, `heddleengine/doc.go:52-64`, `docs/overview.md:378`, `pattern/PATTERN-heddle-instructions.md:47-55`.
   - Missed: `pattern/PATTERN-heddle-instructions.md:18`. Not covered (finding 1).
7. **PATTERN entries**
   - No declared PATTERN changes are in the directive.
   - The `PATTERN.md:55` one-liner is unchanged and still accurate.
   - The background's `Rule:` line (`:8`) is unchanged and still accurate.
   - Covered.
8. **Commit message and trailers**
   - The single commit 6066e6d44 names all five files and the index, and carries no `Pattern-Departure`, `Loosened-Check` or `Root-Cause` trailer.
   - Nothing in the affected set needs one. Covered.

**Findings**

1. **LOW · consistency** · `pattern/PATTERN-heddle-instructions.md:18`
   - Summary: the operator-layer bullet still says "`HEDDLE.md` leaves it out". The operator layer is now left out of every file `BoltFiles` lists, and `HEDDLE.md` no longer shows any entry text. The sentence names one file of the set where the rest of the diff speaks of all of them.
   - Evidence: `pattern/PATTERN-heddle-instructions.md:18` against `internal/heddleengine/doc.go:194` ("The files leave the operator layer out") and `internal/heddleengine/overview.go:91-101` (`readBoltLayers`, used by every view).
   - Fix: say the files at the Bolt checkout's root leave it out, for example "the Bolt files `heddleengine.BoltFiles` lists leave it out".

No other member of the affected set is left wrong.

**Tool calls**
- grep for remaining callers and readers of `RenderOverview`, `RenderOrchPrompt`, the file-name constants, `overviewPlaces`, `reachedTableRows` and the prompt-target literals, plus non-Go files naming `HEDDLE.md`/`ORCH.md` and the `PATTERN.md` entry: the manifest's grep had excluded test files and `PATTERN.md`.
- sed of the reconcile tests naming the overview (`ensure_crossmodule_integration_test.go` and `ensure_integration_test.go:835-870`): these assert the restore and leave-as-is behaviour the diff changes, and the manifest lacked them.
- grep of every `Claims` implementation plus the tail of the restore test (`:870-890`): to check for a claim overlap with the new names and for the status check after restore.
- sed of `boardengine/replay.go:40-75`: the board replayer's `Claims` rule, one hop beyond the manifest.
- grep of `isBoardOverview`: the board's overview-file claim pattern, needed to rule out an overlap with the new file names.

I created no throwaway repositories.
