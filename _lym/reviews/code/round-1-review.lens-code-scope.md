```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the goal points of the board entry, which is the answer key here (a decision record with no plan).

**Decisions.** The record's `## Goal` has these points. It has no `Added after Discussion` entries and no `## Rulings`.
- **G0:** make a status-bar refresh cost close to nothing. The entry names the processes it saw: `lym claude statusline`, `lym beam autonomy-bar`, `lym slack bar`, `lym fabric sync-status` and `lym gate status`.
- **G1:** measure first what one call of each bar command spends its time on: process start, config and hub loading, git, board or creel reads.
- **G2:** the bars are pushed, never polled. reed's watchdog computes each bar's text and sets it in tmux variables, so a refresh starts no lym process.
- **G3:** the watchdog reads run state from the records the dobby and creel keep, and the dobby keeps to driving runs.
- **G4:** report the load before and after with the same number of runs.

**Changes, each traced to a decision.**
- **C1** — the formats in `internal/reedengine/bar.go` read `@lym_sync_status`, `@lym_slack_state` and `@lym_autonomy_state` instead of `#()` jobs. `TestStatusFormats_RunNoJob` pins that no format line holds a job. → G2 (and G0 for the three tmux jobs).
- **C2** — the bar push: `internal/reedcli/barpush.go`, the `runWatchdogLoop` and `watchdogCmd` wiring, `watchdogBarSources` in `cli.go`, and `internal/reedengine/barstate.go` (`PushBarState`, `barStatePushes`). → G2.
- **C3** — the bar refresh signal: `RequestBarRefresh`, called by `slackcli.reportToggle` and by the `autonomy-step` verb through `stepAutonomy`'s new hub path return. → forced by C2: without it a click would wait for the push's cadence, where a job showed it at the next redraw.
- **C4** — `enterSession` reads the button place once and gives prime and beam sessions an orch directory for the roster. → forced by C2: the push needs each session's orch, which `@lym_orch_dir` used to hand the jobs. A side effect: a prime or beam session with no action-row buttons now shows its toggles. The change description declares this.
- **C5** — the hidden verbs `slack bar`, `beam autonomy-bar` and `fabric sync-status` are removed, along with their compose functions, pins, options, the roleguard exemption, the arity row and the worktree-free entry. → forced by C1 and C2: nothing calls them any more.
- **C6** — `slackcli.BarLine` and `fabriccli.SyncStatusLine` are exported, and the autonomy word map moves to `reedcli`. → forced by C2: the watchdog computes in its own process what the verbs used to print.
- **C7** — docs and rule documents: `docs/overview.md`, the `reedengine` and `reedcli` package docs, the `beamcli` doc, `pattern/PATTERN-daemon-wakeups.md`, and the new `barpush.go` entry in `cmd/lym/daemonwakeups_test.go`. → forced by C2 and C5.
- **C8** — test updates: attach and window-size pin counts, the bindings and panebin tests, `TestBarLine`, `TestToggle`'s refresh assertion, the fabric push and status flow, roleguard, and the `stepAutonomy` integration test. → forced by C1 to C6.

No change is unrequested scope.

**Decisions, each with the changes that build it.**
- **G0:** C1 to C8 cover the three tmux jobs. Nothing covers `lym claude statusline` or `lym gate status`.
- **G1:** no change in the diff. The change description gives only wall and CPU totals per call, without the split the goal asks for.
- **G2:** C1 and C2, with C3 to C8 forced by them.
- **G3:** none, as the second finding explains.
- **G4:** none. The change description defers it.

**Findings**

1. **MEDIUM · decision** — `_lym/landing/summary.md`, "Claude Code's own status line is out of scope".
   G0 names `lym claude statusline` among the processes a refresh starts, and G2 asks for every bar to be pushed. The writer dropped Claude Code's status line on their own call, with no ruling or added entry in the record.
   The status line still runs `lym claude statusline` as a process per refresh (`internal/shuttleengine/claudeengine/statusline.go:45-52`). The summary measured it at 44 ms wall and 58 ms CPU per call, about the same as the verbs the diff removes.
   Fix: leave the code as it is and defer the finding to the run's parent. Its only sound change is a ruling on that narrowing, or a board note for a new task.

2. **MEDIUM · decision** — `_lym/landing/summary.md`, "What changes" and "Design decisions".
   G3, "the watchdog reads run state from the records the dobby and creel keep", has no change behind it. The pushed fields are the Slack forwarding and presence (`slackcli.BarLine`), the `beam.autonomy` config chain (`autonomyStateLine` → `hubgeom.AutonomyQuietly`) and the push ledger (`fabriccli.SyncStatusLine`). None is run state from the dobby's or creel's records.
   The only bar that shows run state is Claude Code's status line, which finding 1 covers. The summary never says G3 is left out.
   Fix: defer to the parent together with finding 1, and have the change description name G3 as left out.

3. **MEDIUM · decision** — `_lym/landing/summary.md`, "No after figures yet".
   G4 asks for the load before and after with the same number of runs. The summary gives no before figure for the whole hub, only times per call of each verb. It gives no after figure, and puts the measurement off until after the merge.
   That is a deviation from the board entry with no parent ruling.
   Fix: defer to the parent, who rules whether measuring after the merge is acceptable or asks for the measurement before the landing.

4. **LOW · scope** — `_lym/landing/summary.md`, the measurement table.
   G1 asks what one call spends its time on: process start, config and hub loading, git, board or creel reads. The table gives only wall and CPU totals per call.
   The split is inferred, not measured: "the empty-directory calls … still cost about half, so process start and wiring dominate". `lym gate status` is not measured; the summary only says reed does not start it.
   Fix: add the split per phase for each measured command to the change description, or state that only totals were taken.

Tool calls:
1. Read `internal/shuttleengine/claudeengine/statusline.go`'s `statusLineCommand` and searched for `gate status` callers outside `internal/gate*`. My context did not show what Claude Code's status line runs, which finding 1 rests on.

No throwaway repositories were created.
