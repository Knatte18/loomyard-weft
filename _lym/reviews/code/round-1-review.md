---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    location: docs/research/tmux-control-mode-probe/probe_linux_test.go#nameRepairRead
    summary: The watchdog's name repair runs 5 tmux processes, not 3, so the report's table row, the test's replay and the 250-process schedule count are wrong
    fix: "In probe_linux_test.go, make nameRepairRead return the five calls `(*Engine).repairNames` in internal/reedengine/namerepair.go makes, in its order: `has-session -t =<session>`; `display-message -p -t =<session>: paneGenerationFormat` (loadOrInitStateLocked → adoptPaneGenerationLocked); `list-panes -s -t =<session> -F sessionPaneWindowFormat` (listStrandPanes → strandWindowTarget → shellWindow); `list-panes -t <window> -F paneListFormat`; `list-panes -s -t =<session> -F windowPaneFormat`. It runs under withTryOpLock, which does not read the bindings stamp, so no `display-message #{@lym_bindings_build}`. Update its doc comment to match. In docs/research/tmux-control-mode-probe.md, change the pane-title repair row (line 59) to `5` tmux processes per read and `5 to 30 per session`. Then re-run the four runs by hand, one per call, with `lym gate test --tier 2 --host local ./docs/research/tmux-control-mode-probe -- -run '^TestPollingAgainstControlMode$/^<run>$' -v` for poll_1, control_1, poll_2, control_2, and replace the measurement table and every figure derived from it: the process count (252 by the corrected schedule), the bullet at line 112 (12 watchdog calls), the Verdict's figures and the matching figures in _lym/landing/summary.md. If the re-run is not possible, leave the test and the measured rows as they are and instead add a sentence under Measurement stating that the polling arm replayed 3 of the name repair's 5 calls, so it started 2 fewer processes a minute than lym; still correct the table row."
  - id: F2
    severity: MEDIUM
    class: design
    location: docs/research/tmux-control-mode-probe.md:38
    summary: "The report and change description say no code uses set-hook, but reed pins a set-hook (unseenClearHookName) at session boot in internal/reedengine/windowsize.go:135"
    fix: "In docs/research/tmux-control-mode-probe.md line 38, replace the sentence with one that holds: no code uses `-C`, `pipe-pane` or `wait-for`, and the one `set-hook`, pinned at session boot off Windows in `internal/reedengine/windowsize.go`, clears a window's unseen mark when it is selected and reads nothing for lym. In _lym/landing/summary.md, change the first Findings bullet the same way."
  - id: F3
    severity: LOW
    class: consistency
    location: docs/research/tmux-control-mode-probe.md:51
    summary: The capture and wait-mark derivations name the wrong calls; both run all six status-read calls, since resolvePaneInThisSessionLocked lists the window lookup, the window's panes and the session's panes
    fix: "In docs/research/tmux-control-mode-probe.md, rewrite line 51 to: A pane capture runs the status read's six calls, the last three through its pane check, plus `capture-pane`, seven processes. Rewrite line 52 to: Setting or clearing a pane's wait mark runs the same six plus two `set-option -p` calls, eight processes. The totals stay; only the derivations change (internal/reedengine/io.go, resolvePaneInThisSessionLocked → listStrandAndWindowPanes)."
  - id: F4
    severity: LOW
    class: design
    location: docs/research/tmux-control-mode-probe.md:169
    summary: The list of notifications psmux's format_notification emits leaves out several it does emit, yet reads as complete
    fix: "In docs/research/tmux-control-mode-probe.md, the psmux bullet that opens at line 169: add `%session-renamed`, `%session-window-changed`, `%client-detached`, `%client-session-changed`, `%paste-buffer-changed` and `%paste-buffer-deleted`, which `format_notification` in src/control.rs at 05764f18 also formats; or reword the bullet to say it lists the notifications lym's reads would use, not all of them."
  - id: F5
    severity: LOW
    class: design
    location: docs/research/tmux-control-mode-probe.md:173
    summary: "psmux at the cited commit also has an opt-in shared server mode (PSMUX_SERVER_MODE=shared, issue #798) that holds every session of a namespace in one server; the report states one session per server without that qualification, which bears on a client per hub server on Windows"
    fix: "In docs/research/tmux-control-mode-probe.md line 173, qualify the bullet: by default psmux runs one server per session, so it has no `%unlinked-window-*` notifications and a psmux hub has a server per session; at 05764f18 an opt-in shared mode (`PSMUX_SERVER_MODE=shared` or `set -s server-mode shared`, src/server/shared/mod.rs) holds a namespace's sessions in one server, and a control client there is still its own session's. Add that this mode was not examined further."
  - id: F6
    severity: LOW
    class: scope
    location: docs/research/tmux-control-mode-probe/probe_linux_test.go:35
    summary: The 50 s window departs from the entry's 60 s with a sound reason (a package's tier-run time budget), but no commit of the range carries a Pattern-Departure trailer naming the constraint that forbids the entry's way
    fix: "Keep measureWindow at 50 s. The fixer's commit carries a trailer `Pattern-Departure: PATTERN-test-speed — a package's tier run stays within its time budget, and a 60 s window with its warmup and setup ran past it, so each arm measures 50 s and the per-minute figures scale from it`. Unverified: the hub's `gate.package_budget_sec` value, which this worktree does not track; the 60 s figure is the writer's claim in the report and the change description."
  - id: F7
    severity: LOW
    class: consistency
    location: docs/research/tmux-control-mode-probe.md:1
    summary: "The study departs from the index's layout: a study with scripts beside it is a folder holding report.md, grouped under its topic, but this one is a top-level report with a sibling folder, listed under reed while stored outside docs/research/reed/"
    fix: "Move docs/research/tmux-control-mode-probe.md to docs/research/reed/tmux-control-mode-probe/report.md, and docs/research/tmux-control-mode-probe/probe_linux_test.go and testmain_test.go into that same folder. In the report, change the test links to `probe_linux_test.go` and the run command's package to `./docs/research/reed/tmux-control-mode-probe`. In docs/research/README.md line 342, change the entry to `- [tmux-control-mode-probe](reed/tmux-control-mode-probe/report.md)` and its test link to `reed/tmux-control-mode-probe/probe_linux_test.go`."
---

### [MEDIUM] Name repair is five tmux processes, not three

**Location:** `docs/research/tmux-control-mode-probe/probe_linux_test.go#nameRepairRead`, and the report's table row at `docs/research/tmux-control-mode-probe.md:59`.

**Issue:** `(*Engine).repairNames` (`internal/reedengine/namerepair.go:148`) calls `hasSession`, then `loadOrInitStateLocked`, which reads the pane generation with `display-message` (`generation.go:90`), then `listStrandAndWindowPanes`, which runs the shell-window lookup `list-panes -s … sessionPaneWindowFormat` (`windowtarget.go:45`), `list-panes -t <window>` and `list-panes -s … windowPaneFormat`.
That is five processes; `withTryOpLock` skips the bindings stamp.
The report's row gives 3 and "3 to 18 per session", and the test's `nameRepairRead` replays only three of them,
so the focus question "do the argv, formats, order and schedule match what lym runs" fails for this read.
The measured effect is small (2 of 250 processes in the window), but the report presents the replay as lym's own schedule.

### [MEDIUM] The report says no code uses `set-hook`

**Location:** `docs/research/tmux-control-mode-probe.md:38`

**Issue:** `internal/reedengine/windowsize.go:135` runs `set-hook -t =<session>: <unseenClearHookName> "set-option -w -u @lym_unseen"` at boot off Windows.
The hook is not a read, so the study's counts stand, but the sentence is false as written, and `_lym/landing/summary.md` repeats it.

### [LOW] Capture and wait-mark derivations name the wrong calls

**Location:** `docs/research/tmux-control-mode-probe.md:51`

**Issue:** `capturePane` and `SetWaitMark` (`internal/reedengine/io.go`) both call `resolvePaneInThisSessionLocked`, which runs `listStrandAndWindowPanes`: the window lookup, the window's panes and the session's panes.
So a capture is all six status calls plus `capture-pane`, not "less the sixth", and a wait mark is six plus two `set-option`, not "the first five plus two".
The totals, seven and eight, are right.

### [LOW] psmux notification list is incomplete

**Location:** `docs/research/tmux-control-mode-probe.md:169`

**Issue:** `format_notification` in `src/control.rs` at `05764f18` also formats `%session-renamed`, `%session-window-changed`, `%client-detached`, `%client-session-changed`, `%paste-buffer-changed` and `%paste-buffer-deleted`.
The bullet's "emits … It also emits …" reads as the full set.

### [LOW] psmux's shared server mode goes unmentioned

**Location:** `docs/research/tmux-control-mode-probe.md:173`

**Issue:** At the cited commit, `src/server/shared/mod.rs` adds an opt-in mode, `PSMUX_SERVER_MODE=shared` or `set -s server-mode shared`, in which one server holds every session of a namespace (issue #798).
The default remains one server per session, as `docs/control-mode.md` says, so the bullet is true by default but unqualified,
and the entry asks whether a client per hub server would pay, which this mode changes on Windows.

### [LOW] 50 s window departs from the entry without a trailer

**Location:** `docs/research/tmux-control-mode-probe/probe_linux_test.go:35`

**Issue:** The entry asks for 60 s per arm.
The report (line 98) and the change description give the reason: a 60 s window plus warmup and setup overruns a package's 60 s budget in one tier run, which PATTERN-test-speed's "A package stays within its time budget" enforces.
The departure is sound, and the per-minute figures scale linearly from 50 s, with the scaling stated (250 in 50 s → 300 a minute, 0.74 s → 0.9 s).
No commit of the range carries a `Pattern-Departure:` trailer naming that entry, which the rubric asks of a difference from the answer key.

### [LOW] Study layout departs from the index's convention

**Location:** `docs/research/tmux-control-mode-probe.md:1`

**Issue:** `docs/research/README.md` defines a study as a single report file, or a folder that holds `report.md` beside its scripts and data, grouped by topic.
This study has a top-level report and a sibling folder holding its test, and its index entry sits under `## reed` while the files sit outside `docs/research/reed/`.

## Rejected

- The status read's six calls: checked against `(*Engine).Status` (`internal/reedengine/lifecycle.go:1253`), `withOpLock` → `repinStaleBindingsLocked` (stamp read when the build has a VCS revision), `requireSessionLocked` → `hasSession`, `loadOrInitStateLocked` → pane generation, and `listStrandAndWindowPanes`. The test's argv, formats, targets and order match the constants in `overlay.go`, `ownwindow.go`, `windowtarget.go` and `generation.go`.
- Intervals: the wait loop's liveness check every 10th 1 s poll (`shuttle` template defaults), the orch watcher's 2 s `orch.poll_interval_ms` through `StrandPresence` → reed status, the memory watch and session discovery at 5 s doubling to 60 s, name repair at 10 s doubling to 60 s, creel's probe at 1 s to 8 s and sweep at 30 to 50 s, and the bar's `status-interval` 5 all match the code. The gate-pending and reply-hold figures (16 per evaluation, 84 a minute) follow from the corrected per-call counts.
- Arithmetic: 1.5 percent of a core, 3.3 times the bytes, about 5.7 KB/s, about 6 ms wall and 3 ms CPU per call, 300 a minute and 60 percent all follow from the table.
- Comparability of the arms: both read server CPU from `/proc/<pid>/stat` over the window (the control arm's span also holds its attach and detach, which only raises its figure), client CPU from each tmux process's rusage, and bytes from tmux's standard output. The control client's subscription covers the facts the status read decides liveness from; the report names the rest as stand-ins, not as measured.
- tmux control-mode claims: one session's `%output` per client, `refresh-client -B` checked at most once a second, `%unlinked-window-*`, octal-escaped `%output`, `pause-after` with `%pause` and `%extended-output`, and `refresh-client -C` hold for tmux 3.6. "A client per hub server" is answered as a client per session or one that switches.
- The other psmux claims (version 3.4.0 at `05764f18`, the 5 s write timeout, `-A …:pause` accepted with no effect, the command subset, the alternate-screen behaviour) match `docs/control-mode.md` and the source at that commit.
- The test's `/proc/<pid>/stat` field indices (utime and stime at 11 and 12 after the closing parenthesis) are correct, and the goroutine's writes to the reading are ordered before the reads by the channel.
- The preamble and index entry meet PATTERN-research-preamble: the five fields, `status: open`, and an outcome opening with `open`.
