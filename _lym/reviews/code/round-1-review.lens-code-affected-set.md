```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set review. For each change, find what reads, calls or asserts it, and report any of those the diff leaves wrong.

**What each change touches, and whether it is covered**

- **Verb renamed from `autonomy-step` to `autonomy-set &lt;button&gt;`** (`AutonomyStepVerb` became `AutonomySetVerb`; the step function became `setAutonomy`). Readers: `beamcli/cli.go`, `beamcli/doc.go`, `panebin.go` and `panebin_test.go`, the `docs/overview.md` beam entry (line 982) and the autonomy section (line 2307), and the beamcli unit and integration tests. All of these are covered. One is not: `docs/overview.md:1132` in the slack module entry.
- **Constants renamed from `AutonomyToggle*` to `AutonomyButton*`**: `reedcli/barpush.go` and `barpush_test.go`, plus `beamcli` `autonomyButtonLevels`. Covered. A whole-repo grep outside `_lym`, `.lym` and research finds no other user.
- **The `autonomy` range became `autonomy-off`, `autonomy-halts` and `autonomy-full`, with a prefix click condition.** Readers: `bindings.go` and `bindings_test.go`, the `bar.go` formats, `bar_test.go` and the tmuxrec recordings. Covered. No other range starts with `autonomy-`: the other ranges are follow, slack, away, rc, `lymbtn*`, shell, window and session.
- **Line 3 split into `statusFormatToggles` and a new `statusFormatActions` on line 4.** Readers:
  - Covered: `windowsize_test.go`, `bindings_test.go` (the per-format failure count), the `bindings_integration_test.go` click rows and the `status` line count, `attach_test.go` (21 to 22 calls), `smoke_selvage_keepalive_test.go`, the four tmuxrec recordings, and the comments in `bar.go`, `buttonrow.go` and `windowsize.go`.
  - Not covered: the stale-build re-pin path, `bindings.go:250-270` `repinStaleBindingsLocked`, which runs from `lock.go:256` on every op. It re-pins the four global formats but not each session's `status` count.
  - Partly covered: `bar_integration_test.go` keeps the name `TestBar_ThreeLinesExpandAsAClientRendersThem`. That is accurate, since it expands three lines, but it never expands line 4. Not a finding.
- **The session's `status` count is now `len(statusFormats)`.** It is written only by `pinGeometryOptionsLocked`, which runs at boot (`lifecycle.go:636`) and in the attach pre-flight (`attach.go:100`). It is not written by `repinStaleBindingsLocked`. See finding 1.
- **The no-op click when the orch already reads the clicked level.** The doc comments and the Long text describe it, and the integration test clicks full twice. Covered.
- **The tmuxrec recordings now hold edited calls.** Their `source` block still names the recording command and the date 2026-12-10. PATTERN-test-stand-ins applies. See finding 3.
- **Declared PATTERN changes:** the directive declares none, so there is nothing to land.
- **Commit messages and departures:** no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers. Assertions that were removed were replaced by stricter ones: the exact `wantAutonomy` and `wantActions` checks, and the prefix-dispatch assertion. Covered.
- **Stencils:** none reference the toggle or the step verb. Covered.

**Findings**

1. **MEDIUM, design.** Location: `internal/reedengine/bindings.go:250` (`repinStaleBindingsLocked`).
   - When a newer build re-pins a server that an older build set up, it pins `status-format[0..3]` but leaves each session's `status` at 3. Line 4, the action row with HALT and the configured buttons, is then cut off.
   - This hits every session the new build has not booted or attached. Moving to another session with the session click does not re-pin, so its bar stays at three lines.
   - The line count is the per-session part of what `statusFormats` now decides, and this re-pin path never re-applies it.
   - Evidence: `bindings.go:263-268` loops only over `statusFormatPinArgvs` and then calls `pinBindingsLocked`. Only `windowsize.go:139` sets `status`, and it is reached only from `lifecycle.go:636` and `attach.go:100`.

2. **LOW, consistency.** Location: `docs/overview.md:1132`.
   - The slack module entry still says the bar shows autonomy as the `auto off`, `auto halts` or `auto full` toggle, and that a click steps the level off, halts, full and back to off.
   - The diff changed this behaviour and updated lines 730, 982 and 2307 of the same doc, but missed this line.
   - Evidence: `docs/overview.md:1132`.

3. **MEDIUM, design.** Location: the four `internal/testkit/tmuxrec/testdata/session-*.json` files.
   - The calls in these recordings were edited by hand: the new `status-format[2]`, the added `status-format[3]` entry and `status` changed to "4".
   - Their `source` block still says they came from `lym gate test --tier 2 ... TestRecordings_RealTmux -tmuxrec.write` on 2026-12-10. The new `status-format[3]` string writes `&lt;` and `&gt;` literally, where the recorder writes `<` and `>`, which shows it was not recorded.
   - PATTERN-test-stand-ins says a recording names the run that produced it, and that a test writes no new content into one. Re-recording with the named tier-2 command, limited to the `./internal/testkit/tmuxrec` package, fixes it.
   - Evidence: `session-ends.json` lines 2-7 (source) and the diff lines adding `status-format[3]`; `pattern/PATTERN-test-stand-ins.md`, "Something outside the repository".

**Tool calls**
1. Grepped docs, stencils, PATTERN.md and pattern/ for stale bar and toggle wording, and read `bar.go:140-160` and the bar section of reedengine `doc.go`. The manifest's grep covered only `internal`, `cmd` and `docs`, and only some phrasings.
2. Read `docs/overview.md:1120-1140` and the bar lines in overview. I needed the context of the stale line 1132 that call 1 surfaced.
3. Grepped the whole repo for the retired verb and toggle names. This ruled out readers outside the directories already searched, such as stencils and scripts.

I created no throwaway repositories.
