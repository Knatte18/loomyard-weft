```yaml
lens: existing-paths
outcome: reported
```

Existing-paths lens over D1–D7: for each seam, state and file the decisions add, which existing code paths write or read them, and whether the design's result survives those paths.

**Paths traced, per decision**

- D2/D3, the hook commands replay runs: the "hidden `lym` hook verbs" in settings.json. **Breaks.** The edit-record hook and the batching-nudge hook both run a bare `lym` from `PATH`, not the engine's `lymPath`. Both are installed by default (`batching_nudge.enabled: true`, `edit_loop_edits: 3` for any run that is not interactive).
- D2, the replay selection "never creel's", for the Stop event. **Breaks.** In a hub (`dirs.Board` set), `buildSettings` replaces the Stop recording with one merged command, `creelStopHookCommand`. That command holds creel's delivery and the events recording together, so a selection by command can't run one without the other.
- D3, the `lym` path seam versus the existing `LymBinary` package var. **Partly survives.** `LymBinary` reaches only the python guard and the status line. The seam leaves out the bare-`lym` verbs above and creel's commands.
- D3, provider home and config-dir readers. **Survives**, with one gap. `knownConfigDirs`, `registryDirs` and `claudeConfigDir` read `HOME`, `CLAUDE_CONFIG_DIR`, the listed accounts' dirs and the env module. The seam covers the engine, but not a hook command the replay spawns: the bare-`lym` edit and nudge verbs build their own engine through `shuttleengines.EditRecorder` and `BatchingNudger`, which pass no seams.
- D3, process reads: `ProcessLiveness`, `checkResumable` and `SessionHolder` all go through `registryDirs`, `proc.IsAlive` and `proc.StartTime`. **Survives** if the seam covers all three engine methods. The record names only "liveness and start time".
- D4, the replay clock versus runner paths that bypass the clock:
  - `inputSleep` is a package-level `time.Sleep` used for the send settle and the pane probe. **Breaks** the claim that "each sleep returns at once and advances the time".
  - `newRunID` (`crypto/rand`) names the run directory, which the launch pointer, `settings.json` paths and hook commands carry. **Breaks** D4's binding: the value is random, has no seam, and is not in D4's placeholder list.
  - `run.go`'s `CreatedAt`, `time.Now()` and `os.Getpid()` go into `run.json` only, which the runner reads back but replay doesn't match on. **Survives.**
- D4, transcript timestamps read by `newestEntryInterrupt` and `TurnStartInterrupt` (through `sessionread.go` and `send.go`). **Breaks** "one time base": provider-file timestamps keep the recording day's wall time, and only hook stamps are moved onto the replay clock.
- D4, derived values in provider files and hook payloads (`transcript_path` under an encoded cwd, registry file names `&lt;pid&gt;.json`). **Breaks.** `tmuxrec`'s `Bindings.placehold` and `bind` do plain string replacement, so an encoded path is never bound.
- D2, recorder root comparison versus lym's own writes under the worktree. **Breaks.** `NewRunner` sets `paneCwd` to the anchor, and `runDirRoot` puts the run directory at `&lt;anchor&gt;/.lym/shuttle/&lt;runid&gt;`, holding `events.jsonl`, `settings.json`, edit records and the activity stamp. A root comparison takes these as agent worktree writes. Replaying them would write lym's formats by hand, against D2's own rationale.
- D2, the commit effect versus git's writes. **Breaks**, as the record stands. A linked worktree's index and objects live in the common git dir, outside the bound roots, so every commit meets the "path outside the bound roots" and "index change" refusals.
- D2, the activity stamp `touch` on replay: its mtime is read only by `ReadAgentActivity` and the run-dir sweep, not by the wait loop. **Survives.**
- D5, the `os/exec` exemption runs only hook commands from the world's own `settings.json`. **Survives** for spawning. But the commands it spawns reach bare `lym` on `PATH`, which the bound does not name.
- D7, the default no-recording world versus Finalize paths that reach reed only through the shuttle seams. **Survives.**
- D7, the `fixingSeats` row versus the `culprit` fixture's gate (`test ! -e fail.txt`) and its fix (`git rm` plus commit). **Breaks.** The only fix that passes that gate is a deletion, which D2 refuses to record. The `culprit` fixture is shared by the bisect rows.
- D7, the `spentFixerSeats` rows: the fake writes no report, while D6's `fixer-spent` scenario writes one. **Breaks** today's pinned no-report path. The `seats.runs` and `onRun` hooks are not named as kept wrappers.
- D1, the reed watchdog spawn (`SpawnWatchdog`) refuses a test binary through `selfexec.LymBinary`. **Survives.**

**Findings**

1. BLOCKING · design · `decision-record.md` D2/D3 (hook replay and the `lym` path seam). D2 claims "no bare `lym` from `PATH`" runs, and D3 seams only the engine's `lym` path. The edit-record and batching-nudge hook verbs replay runs are bare `lym` from `PATH`, and they build seamless engines through `shuttleengines`. Evidence: `claudeengine/editrecord.go:27`, `claudeengine/batchingnudge.go:99`, `claudeengine/template.yaml:11`, `shuttleengine/template.yaml:15`, `shuttleengines.go:352-371`.
2. BLOCKING · design · D2 and the D2/D5 acceptance criterion. In a hub run the Stop hook is one merged command holding creel's delivery and the events recording, so "runs the events recording and never creel's commands" can't be selected per command. Evidence: `claudeengine/settings.go:135-141, 598-605`.
3. BLOCKING · design · D2 (worktree-write capture). Comparing the bound roots picks up lym's own run directory under the worktree anchor (`events.jsonl`, settings, edit records, stamp) and git's common-dir writes on commit. The record says nothing about excluding them, so a commit trips its own refusal, or lym formats get replayed by hand. Evidence: `shuttleengine/rundir.go` (`runDirRoot`), `shuttleengine/run.go:171-183` (`paneCwd: anchorPath`).
4. MEDIUM · design · D4 (clock). The runner's `inputSleep` is a package-level real `time.Sleep`, outside `Clock`, so "each sleep returns at once and advances the time" is false for the send settle and pane probe sleeps. Evidence: `shuttleengine/run.go:1589-1590, 1614, 1711`.
5. MEDIUM · design · D3/D4 (ids). The runner's run id comes from `crypto/rand` with no seam, and it names the run directory that the launch pointer and hook paths carry. D4's placeholders don't name it, and D3's seams don't fix it. Evidence: `shuttleengine/rundir.go:56-63`.
6. MEDIUM · design · D4 (time base and bindings). Transcript timestamps read by the interrupt reader stay on the recording's wall time. Encoded-cwd transcript paths and `&lt;pid&gt;.json` registry names are derived values that the string-replace bindings can't bind. Evidence: `claudeengine/prober.go:72-75, 166`, `shuttleengine/sessionread.go:183`, `claudeengine/resume.go:303-326`, `testkit/tmuxrec/tmuxrec.go:209-232`.
7. MEDIUM · design · D7 with D2/D6 (the `fixingSeats` row). The culprit gate passes only once `fail.txt` is deleted, a deletion D2 refuses to record. Changing that shared fixture moves the bisect rows too, and the record says nothing about it. Evidence: `loomcli/finalize_queue_integration_test.go:1724-1731, 1849-1856`.
8. LOW · consistency · D7 (the `spentFixerSeats` rows). Today's fake leaves no report, while `fixer-spent` writes one, so the rows lose the no-report path they pin. The run counts and the hooks at the fixer's turn (`seats.runs`, `onRun`) are kept as a wrapper only for `finalizingSeats`. Evidence: `loomcli/finalize_queue_integration_test.go:198-210, 404-425, 1783`.
9. LOW · design · D3 (process seam). Liveness, resumability and holder lookup are three engine readers of `proc.IsAlive` and `proc.StartTime`; the seam names only "liveness and start time". Evidence: `claudeengine/prober.go:29-31`, `claudeengine/resume.go:144, 150`.

**Tool calls**

1. Grepped the claude and shuttle templates and `registryDirs`: my context lacked the defaults of `batching_nudge` and `edit_loop_edits`, and the other readers of the registry dirs.
2. Grepped `reedengine/spawnwatchdog.go`: my context lacked whether reed spawns a watchdog during replay.
3. Grepped shuttleengine for `ActivityStampFileName` and `ModTime` readers: my context lacked who reads the replayed stamp's mtime.
