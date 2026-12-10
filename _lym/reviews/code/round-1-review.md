---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/tentingrestart.go#restartOnTentingChange
    summary: A tenting restart stops the session before tenter's check start runs, so a refused start (such as a switch turned on over an unapproved _tenter/) kills every idle run's session and ends the run as died, and removes the orch's strand and ends its watcher, instead of a stop that waits for the operator
    fix: "Run tenter's check before anything is stopped. Extract from Runner.launchWithTenter (internal/shuttleengine/tenter.go) the part that resolves tenting.ForAgent and runs the check into a Runner method that returns the Check or the refusal error. In Run.restartOnTentingChange, when want is true, call it before run.relaunchUnderAccount. On an error matching tenting.ErrRefused, or any other check error, leave the session running and restart nothing. Log the refusal with confinement.ApproveLine() once per episode through watch.failures, send it once through run.runner.notifier when one is set, and compare again after tentingCheckEvery. In Runner.TentingChanged, which the orch watcher asks, return the same refusal as an error when a launch now would run inside tenter and the check refuses, so orchengine's restartOnTentingChange logs it through w.tenting.failures and never calls Resume, which removes the orch's strand in orchcli relaunchStrand before launching. Add a row to TestWait_UsageLimitSwitchRelaunchesInTheRun (internal/shuttleengine/accountrelaunch_test.go) where withTenterCheck answers a refusal: the run keeps waiting and no RelaunchStrand call is made. Unverified: that the fixture's check seam reaches this new pre-check path; wire it through r.tenter.check as launchWithTenter does."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/tentingrestart.go#restartOnTentingChange
    summary: The Wait restart has no capability guard, so a switch change stops a run whose engine cannot resume (codex has no SessionResumer) or whose record holds no SessionID, then relaunchSpec fails and endFailedRelaunch ends the run as died
    fix: "In Run.restartOnTentingChange, before probing idleness, return without restarting when run.state.SessionID is empty or run.engine does not implement SessionResumer (the capability checkResume in crashresume.go requires). Log that case at Debug once per run, never at each tick. Note it in the shuttleengine doc.go paragraph on the switch, beside 'A session opened with no run record is not compared'. Only claudeengine implements CheckResume (internal/shuttleengine/claudeengine/resume.go)."
  - id: F3
    severity: BLOCKING
    class: scope
    origin: lens:code-scope
    location: internal/tenting/tenting.go#ForAgent
    summary: The record's rule that Bolt's .git/hooks and .git/config are read-only in every confinement is not reachable from _tenter/, because Bolt's .git is a file whose gitdir points into the weft repository's common dir and no placeholder names that directory, so the summary's route through the bolt placeholder cannot protect them
    fix: "Add a placeholder constant in internal/tenting/tenting.go, such as PlaceholderBoltGitCommonDir = \"bolt_git_common_dir\". In ForAgent, when the grants file declares it and boltDir is not empty, set it to dotgit.Read(boltDir).CommonDir, failing as the git_common_dir branch does. Add a TestForAgent row for it whose Bolt checkout holds a .git file pointing at a separate common dir. Name the placeholder in the shuttleengine doc.go and docs/overview.md sentences that list the machine paths, and in template.yaml's tenting comment. Correct _lym/landing/summary.md's Bolt's git files bullet: the operator's read_only entries name ${bolt_git_common_dir}/hooks and ${bolt_git_common_dir}/config."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/reedengine/hold.go#RelaunchSpec
    summary: A relaunch never updates the strand's Warning, since RelaunchSpec carries only Cmd, ResumeCmd and SessionID, so a restart into tenter on a machine missing a layer shows no warning on the strand's button and a restart out of tenter keeps a stale one
    fix: "Add a Warning string field to reedengine.RelaunchSpec. In RelaunchStrand, store it on the strand record before the strand is launched, so setStrandPaneOptionsLocked sets or unsets @lym_warn from it. In internal/shuttleengine/accountrelaunch.go relaunchUnderAccount, pass launched.Warning in reedSpec. Extend the new accountrelaunch_test.go row ATentingSwitchTurnedOnResumesTheIdleSessionInsideTenter to assert RelaunchStrandCalls[0].Spec.Warning under a withTenterCheck that reports a missing layer."
  - id: F5
    severity: MEDIUM
    class: scope
    origin: lens:code-affected-set
    location: internal/orchcli/cli.go:285
    summary: The record asks for the missing-layer warning by mail to the orch at every start, but noticeNotEnforced reaches anyone only from the four runners that call SetNotifier (loom, batten drive, burler, webster), so the orch's own session, lym shuttle run and the other runners only log it, while docs/overview.md and template.yaml claim it tells the run's parent
    fix: "Give every NewRunner site that has no notifier one that mails the orch. These are internal/orchcli/cli.go:285, shuttlecli/cli.go:144, tendercli/deps.go:426, gatecli/cardfixer.go:143, creelcli/delivery.go:139, weavercli/wiring.go:45, battencli/wire.go:1385, battencli/cancelcmd.go:595, pairteardown/cancel.go:272 and loomcli/looparm.go:212. Use the helper loomcli/wiring.go:718 uses, orchcli.NotifyAsker(location, location.WorktreeName, <program>, line). For the orch's own runner, post the line to the orch strand itself. Unverified: whether every site holds a location and a program name for NotifyAsker; where one does not, log the gap and keep the docs' wording to what is built. Otherwise narrow docs/overview.md's tells the run's parent and template.yaml's warns and tells the run's parent to the runners that notify."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/claudecli/machine.go:341
    summary: operatorLaunchInTenter starts the operator's session unconfined with only a warning when tenting.ForAgent fails on an unparsable _tenter/grants.yaml or an unreadable git common dir, while the runner refuses the same case, and the record allows an unconfined start only when no tenter is found
    fix: "In operatorLaunchInTenter, on a tenting.ForAgent error, fail the launch instead of returning it unchanged. Its error names the cause and confinement.ApproveLine()'s way forward (fix the file, then approve it), as launchWithTenter's does. Change the function to return (shuttleengine.OperatorLaunch, error) and have its caller at machine.go:232 return the error from the command. Keep the warn-and-start-unconfined path for a switch that cannot be read and for no tenter found. Update internal/claudecli/doc.go's tenter paragraph to say a policy lym cannot read refuses the start."
  - id: F7
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/shuttleengine/tenter.go#launchWithTenter
    summary: The record's rule that a Bolt pull bringing in a change to _tenter/ is detected and lym stops cleanly with the approval as the way forward is not built, since nothing at the pull looks at _tenter/ and the change surfaces only at the next launch's check, while running sessions keep the old config
    fix: "site not found — the fixer must find the Bolt pull that brings in records, such as fabricengine's Bolt Pull, which battencli/catchup.go:296 calls, and its hub-pull callers. After a pull that moved Bolt's HEAD, detect whether the pull changed lymdirs.TenterConfigDirName, through gitrepo's diff of the old and new HEAD, since fabricengine is the only package that runs git. When it changed, log and mail the orch that the policy changed and needs tenter approve, naming the approve line, before any later launch is refused. If building this in fabric oversteps PATTERN-fabric-boundary, raise it to the parent as a decision instead: accept that the next launch's refusal is the stop, or build the detection."
  - id: F8
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/areaengine/grantsfile.go
    summary: "The record's line that what is the same for the hub moves from the local grants file into _tenter/ has no change: the area still builds its rules from the machine-local area-<hub key>.grants.yaml, the machine-locality the entry's What was seen names"
    fix: "Defer to the run's parent, who decides between two choices. First, accept that the move is the operator's hand edit of _tenter/ and that the area keeps its own grants file; then the record needs a ruling that says so. Second, build the area reading the hub-wide part of its grants from _tenter/ in Bolt, which widens this run into internal/areaengine."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/tenting/tenting.go#Check
    summary: Check runs tenter from the runner's own process with os.Environ(), not from the pane that starts the session, so a runner started inside a confined agent's tree makes a nested start whose layer report can differ from the pane's, and with an empty ConfigDir an inherited TENTER_CONFIG_DIR steers the check to another directory
    fix: "In Confinement.Check, when c.ConfigDir is empty, remove any inherited TENTER_CONFIG_DIR from cmd.Env, so the check finds the config directory from dir as the pane's start does. Add to Check's doc comment that it runs in the caller's namespaces and environment, and so predicts a pane start only from a caller outside tenter. Unverified: whether any runner that launches sessions runs inside an agent's confinement, and whether a nested tenter start there reports fewer layers. The fixer need not change the nesting behaviour; record it in the comment."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/accountrelaunch.go#relaunchUnderAccount
    summary: relaunchUnderAccount's doc comment and its log lines, and endFailedRelaunch's, still speak only of the switched account, though the function now also runs the tenting restart, so a tenter refusal during a restart logs that the relaunch under the switched account failed
    fix: "Reword relaunchUnderAccount's doc comment opening to relaunch the run's session in its strand, for an account switch, a refused resume or a change of the tenting switch. Reword the log lines in relaunchUnderAccount (relaunched the session under the switched account) and endFailedRelaunch (the relaunch under the switched account failed) to name the relaunch without the account."
  - id: F11
    severity: NIT
    class: consistency
    origin: lens:code-correctness
    location: internal/shuttleengine/accountrelaunch.go:266
    summary: "The relaunch error now carries two prefixes, prepare the relaunched session: shuttle: prepare run:, since prepareLaunch wraps engine.Prepare's error and the caller wraps it again"
    fix: "In relaunchUnderAccount, pass prepareLaunch's error to endFailedRelaunch unwrapped, or wrap it without the prepare the relaunched session prefix."
---

### [BLOCKING] A tenting restart stops the session before the tenter check

**Location:** `internal/shuttleengine/tentingrestart.go#restartOnTentingChange`

**Issue:** `relaunchUnderAccount` calls `stopForRelaunch` first, and only then `prepareLaunch`, where the tenter check runs.
The first switch-on over a `_tenter/` the operator has not approved yet therefore kills every idle run's session.
`endFailedRelaunch` then finalizes the run as died, and the `tenter approve` way forward survives only in a log line.
The orch's restart goes through `orchcli` `relaunchStrand`, which removes the strand before it launches, so a refusal also leaves the orch's session gone and ends the watcher.
The record asks that a refusal be "a stop that waits for the operator".
The summary's Limits section admits the run-ending behaviour, but admitting it does not satisfy the record.

### [BLOCKING] A tenting restart has no capability guard

**Location:** `internal/shuttleengine/tentingrestart.go#restartOnTentingChange`

**Issue:** `relaunchTenting` takes the resume branch of `relaunchSpec`.
That branch fails on an empty `SessionID`, and `checkResume` fails for an engine without `SessionResumer`; only `claudeengine` implements it.
Both failures come after the session was stopped, so a switch change ends every codex run as died.
The account-switch path is safe only because it is gated on `AccountSwitcher`; the tenting path has no gate.

### [BLOCKING] Bolt's git hooks and config cannot be made read-only from `_tenter/`

**Location:** `internal/tenting/tenting.go#ForAgent`

**Issue:** The record requires Bolt's `.git/hooks` and `.git/config` to be read-only in every agent's confinement, because an agent that writes them can plant code that runs unconfined.
The summary assigns this to an operator `read_only` entry "through the `bolt` placeholder".
But `_bolt/.git` is a file holding `gitdir: …/loomyard-weft/.git/worktrees/_bolt`, so the hooks and config live in the weft repository's common directory, outside `${bolt}`.
The `git_common_dir` placeholder names the agent's own worktree's repository, not Bolt's.
That path differs between machines, and no placeholder carries it, so a shared `_tenter/` cannot name it.

### [MEDIUM] A relaunch does not update the strand's warning

**Location:** `internal/reedengine/hold.go#RelaunchSpec`

**Issue:** `RelaunchStrand` relaunches the stored strand, whose `Warning` was set at its first launch.
The relaunch's `launched.Warning` never reaches reed.
A restart into tenter on a machine missing a layer therefore shows no button warning, although the notice was sent, and a restart out of tenter keeps a stale one.

### [MEDIUM] The missing-layer notice reaches the orch from four runners only

**Location:** `internal/orchcli/cli.go:285`

**Issue:** `noticeNotEnforced` sends only through `r.notifier`, and only the loom, batten-drive, burler and webster runners set one.
The orch's own session, `lym shuttle run`, gate card fixers, tender, creel, weaver, pair teardown and the batten wire and cancel runners log the notice and mail no one.
The record asks for mail to the orch at every start, and `docs/overview.md` and `template.yaml` claim the run's parent is told.

### [MEDIUM] The operator launch starts unconfined when the policy cannot be read

**Location:** `internal/claudecli/machine.go:341`

**Issue:** When `ForAgent` fails on `_tenter/grants.yaml`, `operatorLaunchInTenter` warns and starts `lym claude run`/`login` with no confinement, while the runner refuses the same case.
The record allows an unconfined start only for a missing tenter.
A start tenter itself refuses is shown to the operator in their own terminal, since the operator path runs tenter directly, so the missing check start there is no finding.

### [MEDIUM] A Bolt pull that changes `_tenter/` is not detected

**Location:** `internal/shuttleengine/tenter.go#launchWithTenter`

**Issue:** The record asks that such a pull be detected and that lym stop cleanly with the approval as the way forward.
The diff catches the change only at the next launch's check; running sessions keep going, and with F1 a restart then kills them.

### [MEDIUM] The move of hub-wide grants into `_tenter/` is not addressed

**Location:** `internal/areaengine/grantsfile.go`

**Issue:** The area still reads the machine-local grants file that the record's "What was seen" names as the problem.
Whether the move is only the operator's hand edit of `_tenter/` is a call for the parent.

### [LOW] The check start runs in the runner's environment, not the pane's

**Location:** `internal/tenting/tenting.go#Check`

**Issue:** The check inherits the runner's environment and namespaces.
An inherited `TENTER_CONFIG_DIR` with an empty `ConfigDir` points the check at another directory.
A runner inside a confinement makes a nested start whose report can differ from the pane's.
The nesting half is unverified.

### [LOW] The relaunch doc comment and logs still speak of an account switch

**Location:** `internal/shuttleengine/accountrelaunch.go#relaunchUnderAccount`

**Issue:** A tenter refusal during a tenting restart is logged as a failed relaunch under the switched account, which misleads anyone reading the log.

### [NIT] The relaunch error carries two prefixes

**Location:** `internal/shuttleengine/accountrelaunch.go:266`

**Issue:** `prepareLaunch` now adds `shuttle: prepare run:` and the caller still adds `prepare the relaunched session:`.

## Rejected

- PATTERN-sole-parsers breach by `DeclaredPlaceholders` (code-affected-set finding 4).
  The pattern's list is this repository's registry, and the diff adds the entry the background asks for.
  tenter's `ParsePolicy` refuses unknown keys, so reusing it from the v0.2.0 module would refuse a grants file written for a newer tenter; a lenient read of `placeholders` alone is a defensible choice.
- `tentingWanted` counts "switch on but no tenter found" as not wanted (focus).
  This matches the record's launch rule, under which a session with the switch on and no tenter starts unconfined with a warning, so a restart to match it is consistent.
- `tentingNow` cost and the launch-versus-restart handling of a failed read (focus).
  It reads a few small layer files once per half minute per waiting run; a launch keeps the loaded value and a restart skips, which both leave the session as it is.
  No defect.
- Moved functions (focus).
  `checkResume`, `heldTurnEnd`, `strandAddSpec` and `creelFailed` move verbatim, bar `strandAddSpec`'s new `Warning` line, and the moves are named in commit messages ce227413 and c629f97.
- File-length entries (focus).
  The ratchet's three entries drop, which tightens the check.
- `Line` and `runArgs` disagreeing (focus).
  Both sort by name and render `--set name=value`, quoted as one word in the shell form and raw in argv; the tests pin a value with a quote in it.
- The duplicate `tentingCheckEvery` in `orchengine` and `shuttleengine`.
  These are separate mechanisms in separate packages with the same cadence, and neither reads the other's.
- The gate's `_tenter-gate` wrapping.
  `internal/gatecli/tenting.go` is untouched, and `Values` stays nil there.
