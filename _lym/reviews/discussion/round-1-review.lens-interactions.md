```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I checked every pair of decisions that act on the same state, and each criterion and constraint against the decisions it touches.

**Pairs checked**
- D2 (no deletion, no index change) × D6 `fixer-fixed` × D7 `fixingSeats` row: **broken**
- D2 hook selection (never creel's commands) × D1/D3 engine built through `shuttleengines` with a hub's dirs: **broken**
- D2 "no bare `lym` from `PATH`" × D2 "the hidden `lym` hook verbs run" × D3's `lym` path seam: **broken**
- D2/D3 seams × D5 hook spawn (do seam values reach the spawned `sh` and `lym`?): **broken**
- D2 rationale and rejected alternative "write `events.jsonl` by hand" × D5 `tier0` events reading from recorded payloads: **broken**
- D3 seam list × D4 "every value lym chose is a placeholder" (runner's run id and run directory): **broken**
- D2 provider files × D4 bindings (Claude's encoded project-directory path): **broken**
- D3 recording config directory = operator's logged-in one × D2 provider-file capture from that directory: **broken**
- D6 "saves only one that replays" × Constraint "strip anything secret before committing": **broken**
- D6/D7 default world with no recording × the fix-review session on `FixerSeats`: **broken**
- D6 `fixer-spent` "writes its report" × D7 rows on `spentFixerSeats` (no report): **broken**
- D4 scenario config through `configengine` × D7 rows' `deps.Config.Fixer = "claude:test-model"`: **broken** (record is silent)
- D4/D7 OS skip × `PATTERN-test-speed` "No test skips by design": **broken**
- D3 "a recorded launch is the one production sends" × D3 capture step set while recording: **broken** (LOW)
- D2 commits through a committer × D6 `conflict-resolved` neither stages nor commits: held
- D2 "refuse a commit during a merge" × D6 conflict session: held
- D3 stamp-time variable × D4 replay clock: held
- D1 "no session-end usage recorder" × D7 rows: held
- D7 parent-lock wrapper × D1 world runner: held
- D7 `finalizingSeats` wrapper whose first turn runs another leader's Finalize × D7 default world: held (the inner leader's gate is `true`, so it starts no session)
- D8 × `## PATTERN changes` (stand-ins wording "one module" → "modules", test-isolation overview unchanged): held
- D5 `tier0` readers × Constraint "only `shuttleengines` imports a concrete engine": held (the readers run from test files, which the scan does not cover)

**Findings**

1. **BLOCKING · design · D2 × D6/D7 (`decision-record.md` D2, D6 `fixer-fixed`, D7 `fixingSeats`)**
   The fix in the queue row is a deletion plus an index change, and D2 refuses to save a recording that holds either, so no `fixer-fixed` recording can serve the row.
   - Evidence: `internal/loomcli/finalize_queue_integration_test.go:1850-1856` (`git rm -q fail.txt` then commit).
   - The gate the fix must pass is `test ! -e fail.txt` (`:1730`), and `culprit()` builds `fail.txt` (`:1733-1739`).
   - Changing that gate to "edit a file" would change every bisect row built on `failingGate` and `culprit`, and D6/D7 are silent about that.

2. **BLOCKING · design · D2 × D1/D3 (D2 hook bullet; Acceptance criterion "D2, D5: a replayed Stop event runs the events recording and never creel's commands")**
   For an engine told a hub board directory, the Stop recording is not its own command: it is merged into creel's delivery in one command string. "Run the recording, never creel's" therefore cannot be chosen per command, and the criterion cannot be met as written.
   - Evidence: `internal/shuttleengine/claudeengine/settings.go:598-605` (Stop replaced by `creelStopHookCommand`); `:135-141` (one command: delivery, then `recordHeldStop`).
   - The board directory is set whenever `dirs.Board` is non-empty (`claudeengine.go:362-377`), which is the case in the queue hub.

3. **BLOCKING · design · D2 × D3 (D2 "so no bare `lym` from `PATH` … runs"; D3 "its `lym` path for hook commands")**
   The hook verbs D2 says replay runs call a bare `lym` from `PATH`, so the replay does run a bare `lym`.
   - Evidence: `batchingnudge.go:99` (`"lym shuttle " + BatchingHookVerb …`) and `editrecord.go:27` (`"lym shuttle " + EditHookVerb …`).
   - D3's `lym` path seam replaces only `LymBinary`, which feeds the python guard and the status line (`claudeengine.go:243`, `settings.go:266-268, 369-371`).
   - The record sets no `PATH` for the replay's spawn, so these hooks run whatever `lym` the host's `PATH` holds, or fail.

4. **MEDIUM · design · D2/D3 × D5 (D3 "`llmrec` alone fills them"; D5 exemption running `sh`)**
   D3's seams live inside the test process, while the hooks and the `lym` they start run in a separate process.
   - Nothing says how the seam values reach that process: the config directory, home, the stamp-time variable and `PATH` would have to arrive through the spawned process's environment.
   - Otherwise the hook-side `lym` reads the operator's real home: `claudeHomeDir` honours `HOME` (`audit.go:141-147`), and `claudeConfigDir` reads `CLAUDE_CONFIG_DIR` (`scope.go:139-148`).

5. **MEDIUM · design · D2 × D5 (D5 "the events read from the recorded hook payloads" in `tier0`)**
   The `tier0` test spawns nothing, so it cannot run the hook commands that write the events file.
   - The events reader parses lym's own stamp-and-payload format (`settings.go:477-481`).
   - Reading events from bare payloads in `tier0` therefore means writing lym's events lines by hand, which D2's rationale and the rejected alternative "Write `events.jsonl` lines directly" bar (`support-log.md:83-85`).

6. **MEDIUM · design · D3 × D4 (D4 "Every value lym chose is a placeholder")**
   The runner mints each run's directory name at random, outside the engine, and D3 gives it no seam.
   - Evidence: `shuttleengine/rundir.go:56-63` (`newRunID`, `crypto/rand`) under `.lym/shuttle` (`:68-71`).
   - The prompt pointer, the settings path and the events path in the launch line all hold that directory.
   - A `tmuxrec` binding is a fixed map built before the replay (`tmuxrec.go:205-269`), so the value is not known when the binding must be made.

7. **MEDIUM · design · D2 × D4 (D4 "bound in … hook payloads, provider files")**
   Claude Code stores a session's transcript under an encoded form of the working directory, and the hook payloads carry `transcript_path` and `cwd`.
   - That encoded form is derived from a bound directory, and `Bindings.placehold` replaces only the literal value (`tmuxrec.go:209-232`).
   - The record never says how a derived value is bound.

8. **MEDIUM · design · D3 × D2 (D3 "A recording world fills the config directory with the operator's logged-in one"; D2 "it takes provider files from the config directory")**
   D2's "outside the bound roots" refusal covers worktree effects only, so nothing limits which writes under the operator's live config directory become "the session's" provider files.
   - Other live sessions write there at the same time.
   - That directory also holds credentials.
   - The record states no bound on either.

9. **MEDIUM · consistency · D6 × Constraint (D6 "saves only one that replays"; Constraints "reads every recording before committing it, stripping anything secret")**
   Stripping happens after the replay check, so the recording that gets committed is no longer the one that was shown to replay.
   - Editing secrets out also writes content into a recording, which `PATTERN-test-stand-ins` bars: a test "writes no new content into one".

10. **MEDIUM · design · D6 × D7 (D7 "The default … is the world with no recording")**
    Landingshed's fix review also runs a session on `FixerSeats`, and D6 records no fix-review scenario.
    - Evidence: `internal/landingshed/fixreview.go:225` (`deps.FixerSeats.Run(table)`).
    - Today the default `spentFixerSeats` answers that session (`finalize_queue_integration_test.go:91`).
    - A row such as "ARunWithAFixerChangeLeadsNoBatch" (`:512-529`, "The fix review runs with the lock freed") may reach the fix review. If it does, it fails on an unanswered call under the new default instead of pinning its stop.

11. **MEDIUM · design · D6 × D7 (D6 `fixer-spent` "writes its report and ends done without a fix")**
    The fake leaves no report, so today's rows pin the `no-report` end, a different end from a reported turn whose gate fails.
    - Evidence: `finalize_queue_integration_test.go:198-210`; `fixerrun.go:52` (`fixerEndSpent`) vs `:57` (`fixerEndNoReport`).
    - The rows asserting a landing stop and `seats.runs == 1` (`:397-420`, `:1778-1810`) would then pin another path. D7 says only that assertions "follow what the recording wrote".

12. **LOW · consistency · D4 × D7 (D4 "the recorder and every replaying test set it through `configengine`")**
    The queue rows set the fixer model in Go as `deps.Config.Fixer = "claude:test-model"`, not through `configengine` (`finalize_queue_integration_test.go:84`).
    - The model is not a placeholder, so the launch line would not match the recording.
    - D7 does not say the rows take the scenario's model choice.

13. **MEDIUM · design · D4/D7 × `PATTERN-test-speed` (D4 "The world skips on an OS other than the recording's"; D7 "skip on an OS other than the recordings'")**
    The OS skip goes against "No test skips by design".
    - The rule asks that a row bound to one OS is not generated on another, and that a test that means something on one OS alone sits in that OS's file (`pattern/PATTERN-test-speed.md:234-245`).
    - A world-level skip inside rows of a shared file also drops the other-OS coverage those rows give today.

14. **LOW · consistency · D3 (D3 "so a recorded launch is the one production sends")**
    The recording world sets the capture step, which changes the `settings.json` hook commands. The recorded launch's settings are therefore not the ones production writes, and not the ones replay writes either.

**Tool calls**
1. Grepped landingshed for the `FixerSeats` users and how a missing report is handled: the manifest had not reached the fix review's seat use.
2. Read `landingshed/fixerrun.go:44-83` (the fixer end kinds): the manifest held only the header of `fixreview.go`, not how a fixer turn ends.
