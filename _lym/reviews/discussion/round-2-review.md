---
verdict: BLOCKING
findings:
  - id: F20
    carries: F1
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:95
    summary: "D3's start refusal and lym area stop count a record-named host process only when /proc/<pid>/exe is the installed lym, so a host dobby or pusher still running a binary that a deploy replaced by rename (exe reads '<path> (deleted)') and the reed watchdog, which no runproc record names, survive both the start and the stop and keep running outside the area over agent-written hub config and git."
    fix: "In D3 (lines 92-97 and 145-149), define a host-side process of the hub as any process other than the caller, outside the area's scopes, whose /proc/<pid>/exe link reads the installed lym's path or that path with the kernel's ' (deleted)' suffix (proc_pid_exe(5), read on Neve), and whose canonical cwd lies under the hub root; find such processes by scanning /proc as well as through the hub's runproc records, beside the host tmux server and the creel daemon holding daemon.lock. State that this finds a dobby or pusher running a binary replaced by installBinary's rename (tools/deploy/main.go) and the reed watchdog, which internal/reedengine/spawnwatchdog.go starts with its cwd at the hub and registers in no runproc record. Have lym area stop end the ones no record names through runproc.EndProcess, ahead of kill-server, and add lym area stop to the uses of EndProcess in D17's PATTERN-child-processes background change. Extend the D3 tier2 criterion at line 633: a host dobby started before a deploy by rename, and the hub's host reed watchdog, each make lym area start refuse naming lym area stop, and neither lives after lym area stop. Unverified: dobby's and the relay's cwd (not read); if either lies outside the hub root, the record-named route with the ' (deleted)' rule remains its source."
  - id: F21
    severity: BLOCKING
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:117
    summary: "The server environment every agent inherits is the operator's host-shell environment minus a deny list (reed's scrub, stripTraceID, stripIdentityEnv and five named variables), so any other secret the operator exports, such as ANTHROPIC_API_KEY, OPENAI_API_KEY or AWS_* keys, reaches every pane, breaking the Goal's claim that no agent reads a secret outside the area; D6 already builds the attach client's environment from an allow list for this reason."
    fix: "In D3's boot bullet (lines 116-121), build the server's environment from an allow list instead of removing named variables from the supervisor's own: keep only PATH, HOME, USER, LOGNAME, SHELL, TERM, COLORTERM, LANG, LC_*, TZ and the lym variables reed's server spawn passes today, then add D3's TMPDIR, GOTMPDIR, TMUX_TMPDIR, GOCACHE and GOMODCACHE and D11's GIT_CONFIG_COUNT, GIT_CONFIG_KEY_<n> and GIT_CONFIG_VALUE_<n>. Keep the statement that no bus variable reaches the server, so proc's user-bus check never probes systemd-run inside. State the bound: a variable the operator exports reaches no pane unless the list names it. Extend the D3 criterion at line 637: a variable outside the list, such as ANTHROPIC_API_KEY, exported in the shell that runs lym area start is absent from a pane. Unverified: which LYM_ variables the server needs; read reedengine's EnvScrub and the server spawn in internal/reedengine/lifecycle.go to list them."
  - id: F22
    carries: F8
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:64
    summary: "D2's host-side input rule still misses inputs host code runs: other hubs' roots and the operator's other repositories are no input, so an area file write row on a directory above them, such as ~/Code, passes the start and hands every agent the .git/hooks, .git/config and _lym/config of every hub without an area, which host lym, git and VS Code run; D2 states no bound for an operator's write row."
    fix: "In D2 (lines 64-72), add to the host-side inputs every hub root the machine record and the area registry list, other than this hub's own, so a write grant on, under or above one is refused. State D2's bound: a write row on any other directory makes it writable by every agent of the hub, and code a host program runs from there is outside the area's claim; add that non-claim to D16's list. Extend the D2 criterion at line 654: a write row on or above another hub's root is refused at start."
  - id: F23
    carries: F10
    severity: LOW
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:585
    summary: "The pseudo-terminal bound now rests on the claim that TIOCSTI on a terminal other than the caller's controlling one needs CAP_SYS_ADMIN whatever the sysctl, and the Constraint says that source was not read in this run, so the fact deciding whether an area process can inject input into a host shell on the area's 7.1+ kernel is unpinned."
    fix: "In the TIOCSTI Constraint (lines 582-587), pin the controlling-terminal check by reading tiocsti in drivers/tty/tty_io.c at tag v7.1, as the study read v7.1 sources, and record the check and the tag in place of 'not read in this run'. Neve's TIOCSTI(2const) (man-pages 6.17) documents only the legacy_tiocsti condition and not the controlling-terminal check, so it is no pin, and a probe on Neve's 7.0.0-31 cannot isolate the check while legacy_tiocsti reads 0."
  - id: F24
    carries: F19
    severity: LOW
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:579
    summary: "D8's reused-pid guard rests on a pidfd's fdinfo showing Pid as -1 once its process is gone, and the Constraint records that neither the source nor a run was read and leaves an acceptance criterion to find it out, so the fact stays unpinned."
    fix: "Either pin the fact in the Constraint (lines 579-581) by reading pidfd_show_fdinfo at tag v7.1 and recording the line and tag (its file is unverified here, kernel/fork.c or kernel/pid.c), or change D8's liveness check (lines 317-318) to pidfd_send_signal(pidfd, 0, NULL, 0) failing with ESRCH, which pidfd_send_signal(2) on Neve documents as a target that has terminated and been waited on, and state that an EPERM from Landlock's signal scope for a peer in another domain reads as alive. Unverified for the second route: that the signal scope refuses signal 0 with EPERM; the Constraint at line 576 measures it for a signal. The D8 criterion at line 675 stays either way."
prior:
  - id: F1
    status: open
    answer: "The fix's identity test misses host lym processes running a binary replaced by rename and the unregistered reed watchdog; carried as F20."
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: open
    answer: "The rule replaced the enumeration, but other hubs' roots are still no host-side input; carried as F22."
  - id: F9
    status: resolved
  - id: F10
    status: open
    answer: "The new deciding fact, the controlling-terminal check, is cited to kernel source the writer did not read; carried as F23."
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
    answer: "Settled by the added entry 'The Sketch on T2 is the rewrite of P7's records'. That entry also orders the writer to replace the Open risks bullet beginning 'For the parent: P7's stored record and its parts' and its two following lines (decision-record.md:624-626) with the text it gives; the record still holds the old bullet, so the fixer makes that replacement."
  - id: F15
    status: resolved
  - id: F16
    status: resolved
  - id: F17
    status: resolved
  - id: F18
    status: resolved
  - id: F19
    status: open
    answer: "Naming the function and deferring to a criterion leaves the fact unpinned; carried as F24 with a documented alternative."
---

### [BLOCKING] Host lym processes on a replaced binary, and the reed watchdog, survive `lym area start` and `lym area stop`

**Location:** `_lym/discussion/decision-record.md:95`, with the stop at lines 145-149.

**Issue:** F1's fix counts a record-named pid only when `/proc/<pid>/exe` is the installed `lym` and its cwd lies under the hub root.
`installBinary` in `tools/deploy/main.go` replaces the binary by rename, so a process started before a deploy has an exe link reading `<path> (deleted)` (proc_pid_exe(5)).
Only the creel daemon, boardserve, the reed watchdog and the relay exit when their binary is replaced.
A long-lived host dobby or pusher keeps the old binary, passes the start check and is not ended by the stop.
It goes on reading agent-written hub config and running git over agent-written `.git/config` outside the area.
The host reed watchdog (`internal/reedengine/spawnwatchdog.go`) is registered in no `runproc` record and holds no lock D3 names.
It loads the hub's reed config, which agents write, and holds the single-instance lock the in-area watchdog needs.
Four lenses found this independently.
It also breaks the D3 criterion at line 633.

### [BLOCKING] The server environment passes every host-shell secret not on a deny list to every pane

**Location:** `_lym/discussion/decision-record.md:117`

**Issue:** D3 builds the server environment from the supervisor's own, inherited from the host shell that ran `lym area start`.
It removes the engine-injected prefixes, the trace and identity variables and five named variables.
Any other exported secret, such as an LLM provider key or cloud credentials, reaches every agent.
That breaks the Goal's "read a secret outside it", and D16 lists it as no non-claim.
D6 already builds the attach client's environment from an allow list, and its rationale is that no host secret reaches a session.
The server, whose environment every agent inherits, needs the same treatment.

### [MEDIUM] D2's host-side inputs leave out other hubs' roots

**Location:** `_lym/discussion/decision-record.md:64`

**Issue:** This carries F8.
The rule replaced the enumeration, yet a `write` row on `~/Code` lies above no input the rule names.
It passes the start and gives every agent write access to other hubs' hooks, git config and hub config.
Host lym, git and VS Code run those, so the Goal's "persist code that later runs outside it" is broken.
D2 states no bound for an operator's `write` row, as D5 does for `connect` rows.

### [LOW] The TIOCSTI controlling-terminal check is unpinned

**Location:** `_lym/discussion/decision-record.md:585`

**Issue:** This carries F10.
The Constraint pins Neve's 7.0.0-31 sysctl and config.
The area runs on a 7.1+ kernel, so the deciding fact is the controlling-terminal check, which the record cites to source "not read in this run".
Neve's TIOCSTI(2const) documents only the sysctl condition.

### [LOW] The pidfd fdinfo fact behind D8's reused-pid guard is unpinned

**Location:** `_lym/discussion/decision-record.md:579`

**Issue:** This carries F19.
The Constraint names `pidfd_show_fdinfo` but records that neither source nor run was read, and leaves a criterion to find the fact out.
pidfd_send_signal(2), present on Neve, documents `ESRCH` for a terminated and reaped target, which offers a pinned route.

## Rejected

- interactions F-I3 (D7's area-root cwd refusal hits in-area lym under `TMPDIR`): D7 opens by scoping itself to verbs run outside the area.
  Inside, its ancestor area-file check would refuse every verb over the hub, so the pre-run checks read plainly as outside-only.
  Not a BLOCKING defect, and an incremental round raises nothing lower.
- interactions F-I2 and bound-breaker 3 (the stop runs `kill-server` before the scope stop, against its own "last"): a real ordering slip, but LOW, and an incremental round raises new findings only at BLOCKING.
  The writer can reorder it while fixing F20, since the same lines change.
- interactions F-I4 ("D8 to D12" should name D7 to D14) and F-I5 (the supervisor keeps the old binary after `lym area deploy`): LOW, below the incremental bar.
- existing-paths F-C (Konsole `--workdir`): LOW, below the incremental bar.
  The path is the hub root plus the checked name, and the attach takes its working directory by `fchdir`.
- walkthrough F-W1, interactions F-I1, bound-breaker 1, existing-paths F-A and F-B: merged into F20.
- bound-breaker 2: kept as F22, the carry of F8.
