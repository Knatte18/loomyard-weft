```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff I traced its callers, tests, docs and rule files, and noted whether the diff left any of them wrong.

**List: per change, the set found, covered or not**

1. **The `slack bar`, `beam autonomy-bar` and `fabric sync-status` verbs are removed.**
   - Covered: callers, CLI tree registrations (`beamcli/cli.go`, `fabriccli/fabric.go`, `slackcli/cli.go`), `worktreeFreeVerbs`, the arity and roleguard tests, the beamcli package doc and `docs/overview.md`. A grep finds no Go, overview, PATTERN or stencil reference left.
   - Left as is, correctly: the `reexecguard` test and comment use `slack bar` only as sample argv, which is harmless.
   - Exempt: the research data files that quote the verbs are measurement records.
   - Not covered: the typing-lag study test (finding 3).
2. **The `@lym_*_command` options and their compose functions are removed, and the bar reads the pushed options.**
   - Covered: `bindings.go` pin and doc, `bindingLines`, the `panebin` compose tests, `windowsize_test` and `attach_test` counts, `slacktoggle_integration_test`, `bar.go` comments and the `bar_test` constants.
   - The tmuxrec recordings still hold the old formats. They are recordings of tmux, so they are not flagged.
   - Not covered: the `@lym_orch_dir` doc comment in `buttonrow.go` (finding 1).
3. **`stepAutonomy` returns a fourth value, the hub path.**
   - Covered: its one caller, `autonomyStepCmd`, and the integration test.
4. **`syncStatusLine` becomes `SyncStatusLine` / `readSyncStatusLine`.**
   - Covered: the callers in `reedcli/barpush.go` and the fabriccli integration test.
5. **`slackcli.BarLine` is added and `barLine` loses its trailing newline.**
   - Covered: `TestBarLine` and `productionBarSources`.
6. **`AutonomyQuietly` gets a new kind of caller: the long-lived watchdog through `autonomyStateLine`.**
   - Not covered: its doc comment (finding 2).
7. **New: the bar refresh signal, `RequestBarRefresh` and `BarSignalFileName`.**
   - Covered: the slackcli toggle wiring and its test, the beamcli step, and the reedengine doc's fabric-call line.
8. **New loop in `barpush.go`.**
   - Covered: the `cmd/lym/daemonwakeups_test.go` list and `PATTERN-daemon-wakeups.md`. The constants are second-granular, so the scan passes.
9. **`runWatchdogLoop` gets a new `bar` parameter.**
   - Covered: the production caller and `watchdogreap_integration_test`.
10. **Docs.**
    - Covered: reedcli `doc.go`, reedengine `doc.go`, `docs/overview.md`, and the watchdog `Long` text, which the commit says was trimmed to its cap.
11. **Declared PATTERN changes:** the directive declares none, so there is nothing to check.
12. **Commit trailers:** there is no `Pattern-Departure:` or `Loosened-Check:` trailer.
    - The `Root-Cause:` trailer names the `#()` jobs, which is the defect the diff removes.
    - No test assertion was loosened. The removed `sync-status` rows and the `autonomyToggleWord` assertions went with code that was removed.

**Findings**

1. **The `@lym_orch_dir` doc comment is stale.** LOW, consistency. `internal/reedengine/buttonrow.go:24-29`
   - The comment says the Slack and autonomy toggles "both also read that orch's state" through `@lym_orch_dir`.
   - After the diff the toggles read the pushed `@lym_slack_state` and `@lym_autonomy_state`, and the watchdog takes the orch directory from `enterSession`.
   - Only the autonomy click line (`panebin.go:299`) still reads the option, and the Slack click uses `@lym_button_dir`.
   - Fix: say the option is the directory the autonomy toggle's click changes into, and drop the claim that the toggles read state through it.
2. **The `AutonomyQuietly` doc names a caller shape that no longer holds.** LOW, consistency. `internal/hubgeom/autonomy.go:46-48`
   - It says "It serves a reader that runs in a fresh process at each poll. A warning once per episode would repeat at every poll of such a reader."
   - The diff removes that caller, the `autonomy-bar` verb. The only caller left is the long-lived watchdog's `autonomyStateLine` (`internal/reedcli/barpush.go:576`).
   - In the watchdog, episode-deduplicated warnings would not repeat, so the stated reason for logging at Debug alone no longer holds.
   - Fix: restate the reason for the watchdog's per-wake reads, or switch the watchdog to the episode-warning reader.
3. **The typing-lag study's tier-2 test now fails on the changed bar.** MEDIUM, consistency. `docs/research/reed/typing-lag/typinglag_linux_test.go:701-703` (`TestTypingLag`, `tiergate.Require(t, 2)` at line 652)
   - The test calls `t.Fatal("the reed server's status-format lines hold no #() job; want the jobs reed pins")`, and after this diff reed pins no `#()` job (`TestStatusFormats_RunNoJob`).
   - The study's preamble (`docs/research/reed/typing-lag/report.md:3-10`) still says "nothing has yet acted on the study", and the index entry (`docs/research/index.md:348`) is unchanged. The diff removes the status jobs the study measured (`report.md:76`).
   - `PATTERN-research-preamble` asks a change that acts on, declines or replaces a study to update its preamble and index entry. The summary relates this change to the study, saying it removes the job churn but does not act on the study's recommendation.
   - Fix: either keep the study test running against a bar with no jobs (log the job count, don't fail on zero), or record in the preamble and index that the measured jobs are gone, or both.

**Tool calls**
- Searched the repository for references to the removed verbs, options and job wording. My context had no search across docs, stencils, tests and patterns.
- Read the typing-lag study test's job assertion and the report's preamble, which the first search surfaced and my context lacked.
- Checked that test's tier gate and the study's index entry, to judge whether gate tiers reach it and whether `PATTERN-research-preamble` applies.

I created no throwaway repository.
