```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each changed signature, output, option, message or behaviour, I traced its callers, tests, docs and fixtures and flagged any the diff leaves wrong.

**What each change reaches, and whether the diff covers it**

- **`bindingArgvs` gains an `autonomyClick` parameter.**
  - Callers: `bindings.go`, `bindings_test.go` and `windowsize_test.go`.
  - No other caller exists (grep of `internal`).
  - Covered.
- **New server-global options `@lym_autonomy_click_command` and `@lym_autonomy_state_command`, pinned and unset beside the Slack lines.**
  - Covered: the set-option counts in `windowsize_test.go` and `attach_test.go`, and `TestPinBindingsLocked_PinsTheToggleLinesOnlyWhenEverythingResolves`.
  - Not covered: the stored tmux recordings in `internal/testkit/tmuxrec/testdata/session-*.json` still hold the old line-3 status format and option list (finding 4).
- **Status-format line 3 gains the autonomy toggle.**
  - Covered: `bar_test.go`'s order and segment rows.
  - Not covered: the same tmuxrec recordings (finding 4).
- **The bar's state jobs now also run `<lym> beam autonomy-bar`.**
  - The recorder scripts in `bindings_integration_test.go:59` and `:441` now skip `beam`. Covered.
  - No other recorder script in the tree has a `case "$1"` skip list (grep).
  - The test-binary re-exec guard still holds, because both compose functions go through `selfexec.ResolveLymBinary`.
- **`orchDirOption` (`@lym_orch_dir`) gains a second reader, the autonomy click and its state job.**
  - Its doc at `buttonrow.go:24` still names only the Slack toggle (finding 2).
- **`ShowToggleOutcome` gains a second caller, `beamcli`'s autonomy step.**
  - The file header was updated.
  - Its two Debug messages at `slacktoggle.go:26` and `:30` still say "Slack toggle" (finding 3).
- **`bindingLines` and `bindingLinesLocked` gain two autonomy lines.**
  - The inline doc on the fields and the empty-line rule were updated.
  - The type doc at `bindings.go:273` and the function doc at `bindings.go:289` still say "the Slack toggles' state job reads" (finding 3).
- **New hidden verbs `lym beam autonomy-bar` and `autonomy-step`.**
  - `internal/beamcli/doc.go` was updated.
  - `docs/overview.md:909` lists every `lym beam` verb, ending "and the hidden `lym beam dobby`", and is not updated (finding 1).
  - `docs/overview.md:1042` describes the bar's `slack` and `away` toggles; the diff adds no autonomy toggle there (finding 1).
- **`removeSocketFileOnceGone` becomes a wrapper over `removeSocketFileOnceGonePolling`.**
  - Its production callers, `stopserver.go:32` and `overlay.go:325`, keep the old signature. Covered.
- **`Engine` gains `bootPollInterval` and `socketGonePoll`.**
  - `NewOver` sets both.
  - The one other `&Engine{}` literal, `overlay.go:278`, only calls `descendantClosurePIDs`, which reaches neither the boot loop nor the probe. Covered.
- **`reedcli`'s `watchdogListSessions` seam is now used by the watchdog tests.**
  - Production field `cli.go:85`. Covered.
- **The `reedengine` helpers whose tests moved (`repairStrandName`, `untagged`, `strandsWindowMarkerOption`).**
  - They moved to tier-0 files or were deleted along with every use. Covered.
- **Commit messages and departures.**
  - No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer is in the range, so there is nothing to judge here.
  - Loosened assertions in the range are the code-tests lens's subject.
- **Declared PATTERN changes.** The directive declares none, so nothing applies.
- **Repository rules.**
  - `PATTERN-config-key-names`: the step's message renders the key through `autonomyName()` → `configengine.KeyName`. Covered.
  - `PATTERN-child-processes`: the spawn is logged at Info and waited on through `CombinedOutput`; the binary is named through `selfexec.LymBinary`. Covered.

**Findings**

1. **LOW**, consistency, `docs/overview.md:909` and `:1042`.
   - The overview lists every `lym beam` verb, hidden ones included, ending "and the hidden `lym beam dobby`", but does not name the new hidden `autonomy-bar` and `autonomy-step`.
   - Its reed status-bar description names the `slack` and `away` toggles but not the new autonomy toggle.
   - Evidence: `docs/overview.md:909`, `docs/overview.md:1042`; the diff adds the verbs in `internal/beamcli/cli.go`.
2. **LOW**, consistency, `internal/reedengine/buttonrow.go:24`.
   - The `orchDirOption` doc still reads "holding the directory whose orch the session's Slack toggle switches" and "a task, whose session has no toggle".
   - The diff makes the autonomy click change into this directory and the autonomy state job read it, so the comment now describes only one of its readers.
   - Evidence: `buttonrow.go:24-27`; `panebin.go` `composeAutonomyClickCommand` and `composeAutonomyStateCommand` (diff).
3. **NIT**, consistency, `internal/reedengine/slacktoggle.go:26` and `:30`, and `internal/reedengine/bindings.go:273` and `:289`.
   - `ShowToggleOutcome`'s Debug messages still say "a Slack toggle's message" and "after a Slack toggle", but the autonomy step now calls it too, so an autonomy-click failure logs as a Slack one.
   - The `bindingLines` type doc and the `bindingLinesLocked` doc still describe the lines as what "the Slack toggles' state job reads", though the diff adds the autonomy state line to both.
   - Evidence: `slacktoggle.go:26,30`, `bindings.go:273,289`; caller `internal/beamcli/autonomytoggle.go` (`reedengine.ShowToggleOutcome`).
4. **LOW**, consistency, `internal/testkit/tmuxrec/testdata/session-start-stop.json:230` and `:383`, and the sibling `session-*.json` files.
   - The stored real-tmux recordings still hold the old line-3 status format (follow, slack, RC, away, then the action row, with no autonomy toggle) and an option list without the two autonomy options.
   - So they no longer show what reed sets on a real server.
   - `TestRecordings_RealTmux`-style replay compares only `Readings` (`recordings_realtmux_test.go:93`), so nothing fails.
   - The stand-ins answer from recordings, which `PATTERN-test-stand-ins` requires to match the real boundary.
   - Fix: regenerate them with the recorder's write flag.
   - Evidence: `session-start-stop.json:230,383`; `recordings_realtmux_test.go:82-95`.

**Tool calls**

1. A grep for recorder scripts, other `bindingArgvs` callers and files naming the toggle options. My context lacked every reader outside the diff.
2. A read of the tmuxrec recording contents and how they are loaded. The first grep surfaced them, and they were not in my context.
3. A read of how `recordings_realtmux_test.go` compares the recordings. I needed it to tell whether the stale data fails a test.
4. A grep for stale "Slack toggle" wording and docs naming the hidden verbs. That doc and comment set was not in my context.
5. A grep of `docs/overview.md` for its beam-verb list and reed bar description. The fourth call pointed to that doc, and I had not read it.

I created no throwaway repositories.
