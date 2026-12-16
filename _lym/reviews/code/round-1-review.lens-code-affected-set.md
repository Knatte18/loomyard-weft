```yaml
lens: code-affected-set
outcome: reported
```

## code-affected-set report

My lens is code-affected-set: I looked for everything outside the diff's lines that its changes leave wrong. One finding, BLOCKING.

**What each change touches, and whether the diff covers it**

1. **The hub-wide config write now starts the board pusher instead of pushing itself** (`newHubCommit`, `reconcileDefaultLayer`, `startBoardPusher`).
   - Callers `resolveReal` → `setHubWide`, `editHubWide`, `menu` and `applyPreset` reach it only through the `hubCommitFunc` seam. Its signature is unchanged and its comment is updated. Covered.
   - `boardengine.SpawnSync` is used as documented: it returns nil under the skip env, in a tent, or in a test binary. Covered.
   - Each place that described the push is updated in the diff: the package doc (`doc.go:5-9`, `:131-133`), the reconcile help text (`configcli.go:775-776`) and the integration test's doc comment. Covered.
   - `doc.go:120` ("the event record is pushed") is still true, because `RecordEvents` starts the pusher. Not affected.
   - `boardengine.SettleOwedPush` no longer has a configcli caller. Its doc says a caller runs it after each push of the board's checkout, which is still true because configcli no longer pushes. The board pusher settles the ledger through `Sync`. Covered.
   - `PATTERN-pair-remote` ("a push whose result its caller reads stays synchronous"; "Every detached push spawn starts the pusher of its target"): the write no longer reads a push result and starts the target's pusher, so it conforms. `PATTERN-child-processes` spawn logging happens inside `spawnSync`. Covered.
   - `docs/overview.md:617-663` (config section) never said a config write pushes. Not affected.
   - The study in `docs/research/area-trial-lyt-steps-4-7.md` (finding at line 144) and its index entry in `docs/research/README.md:377-383` are **not covered**: see F1.

2. **`applyPreset` drops the envelope's `notice` field and the failed-push branch.**
   - Readers of the preset `notice`: none in docs, stencils or other Go code. The searches of `docs/` and `internal/` found only unrelated `notice` uses. The test field and row are removed in `preset_test.go`. Covered.
   - The `doc.go` preset paragraph lost its failed-push sentences. Covered.

3. **The reconcile apply no longer returns the "committed but did not push" error.**
   - The doc comments on `reconcileDefaultLayer` and in `doc.go`, and the help text, are updated. No test asserted that message. Covered.

4. **Commit messages and departures.** The single commit carries `Root-Cause:` naming the inline push in `newHubCommit` and `reconcileDefaultLayer`, which the diff removes. There is no `Pattern-Departure:` and no `Loosened-Check:` trailer. The removed preset row tests a path that no longer exists, so it is not a loosened check. No PATTERN changes are declared, so nothing had to land.

5. **Stencil wording.** The diff changes no stencil.

**Findings**

- **F1. Severity BLOCKING, class consistency.**
  - Location: `docs/research/area-trial-lyt-steps-4-7.md:3-13` and `docs/research/README.md:377-383`.
  - Summary: the diff acts on the study's finding "A config write in `lyt` blocked for about ten minutes on the records push lock" (line 144). The study's yaml preamble `outcome`, which still ends "nothing has yet acted on the other findings", is not updated, and neither is its index entry. `PATTERN-research-preamble` requires both to change in the same change.
  - Evidence: `docs/research/area-trial-lyt-steps-4-7.md:12` and `:144-145`; `docs/research/README.md:383`; `pattern/PATTERN-research-preamble.md` ("A change that acts on a study, declines it or replaces it updates the report's preamble and its index entry in the same change"); the diff stat lists no file under `docs/research/`.
  - Fix: extend the outcome in both places with one clause saying that a hub-wide config write now commits and leaves the push to the board's pusher, so it no longer waits on the push lock. Keep `status: open`, since other findings remain unacted on.

**Tool calls**

1. Searched docs, `PATTERN.md`, stencils and templates for config, preset or reconcile push wording and for `notice`: the manifest held no doc or stencil readers of the changed behaviour.
2. Searched `docs/overview.md` for `lym config` and the configcli help texts for leftover push or notice wording: same gap.
3. Read `docs/overview.md:617-666`, the config section: to check whether it describes a config push.
4. Read the study's preamble and push-lock lines, its index entry and `pattern/PATTERN-research-preamble.md`: the decision record names this study, and the manifest lacked it.
5. Read the study's lines 140-150, `internal/configcli/doc.go:110-122` and the test files' `notice` references: to quote the study's finding and confirm the event-record doc sentence and the test's notice readers.

I created no throwaway repositories.
