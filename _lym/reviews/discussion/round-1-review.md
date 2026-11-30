---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:75
    summary: Turning the area on over a live hub leaves its host tmux server, the agents in its panes, dobby, creel daemon and relay running outside the area, and D7 then refuses the host verbs that would stop them.
    fix: "In D3, have `lym area start` refuse, before it spawns the supervisor, while the hub has a process outside the area's scopes: a tmux server answering on the host socket `/tmp/tmux-<uid>/<hub key>`, a process in the hub's `runproc` records (dobby, a run, the relay), or a creel daemon holding the hub's `daemon.lock`. The refusal names the way forward `lym area stop`. Widen D3's `lym area stop` so it also ends those host-side processes through `runproc`'s end verbs and kills the host tmux server, D7 already exempting `lym area`. State in D3 that the hub's own creel socket directory is created empty by `lym area start`, so no host daemon's socket is left in it. Add a `tier2` criterion: with a hub running outside an area and its area file written, `lym area start` refuses naming `lym area stop`; after `lym area stop` no host server, dobby or creel daemon of the hub lives and `lym area start` boots."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:405
    summary: The `window` verb checks the worktree path and then hands it to Konsole and the host `lym reed attach`, so an agent that swaps `<hub>/wt` for a symlink into a fake hub under the area root gets a host attach that finds no area file and runs that fake hub's reed `tmux` script on the host.
    fix: "In D13's `window` bullet and D7's attach rule, have the supervisor pass the hub to the attach explicitly (its root and hub key as arguments), and have the host `lym reed attach` take the hub from that argument, never from the cwd. Before it reads anything, the attach opens the worktree with `openat2` and `RESOLVE_NO_SYMLINKS` and `RESOLVE_BENEATH` from a descriptor on that hub root, `fchdir`s into it, and refuses when the descriptor's directory is not a direct child of the root. Extend D3's symlink rule to every working directory a host process takes under an area hub. Add a `tier1` criterion: a `window` request for `<hub>/wt` that is replaced by a symlink into the area root after the check opens no attach outside the area and never runs the linked reed config's `tmux`."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:325
    summary: D9 routes only `proc.CapProcessMemory` and `proc.RunMemoryCapped`. Every in-area gate tier and build runs through `proc.RunScopedVia`, whose `systemd-run` probe fails on the refused bus, so gate runs fall to a per-process `RLIMIT_DATA` limit or start in place with no scope and no low CPU weight, and the record says nothing about it.
    fix: "In D9, add `proc.RunScopedVia` to the calls that inside an area go through `cap-memory` with kind `run`, with the held-child start D9 already gives `RunMemoryCapped`. A limit of 0 asks the verb for a scope with no `MemoryMax` and low CPU weight. Have D3 also remove `XDG_RUNTIME_DIR` from the server environment, so `proc`'s user-bus check (`userBusEnvPrefixes` in `internal/proc/memorycap_linux.go`) never probes `systemd-run` inside. Add a `tier2` D9 criterion: a `lym gate test` tier with a memory limit run from a pane of an area runs its test process tree in a run scope of the area with that `MemoryMax`."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:304
    summary: Removing the area file lifts D7 and the spawn-site refusals at once while in-area processes still live, so host lym and git read agent-written hub config, `.git/config` and hooks again, and a second server can boot outside the area, with no bound stated.
    fix: "In D8's registry bullet and D7, keep a hub refused on the host while any scope of its area holds a process, whether or not its area file exists. Registry readers drop an entry whose area file is gone only once no such scope lives. The refusal names `lym area stop` as the way forward. Add to D16 the statement that once the area is off, host lym and git read the hub state agents wrote. Add a `tier2` criterion: with the area file removed while a pane of the area lives, a host lym verb over the hub refuses naming `lym area stop`, and after `lym area stop` the hub works as one without an area."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:331
    summary: "`kill-scope` accepts any scope the supervisor record lists, which includes the supervisor's own scope and every attach scope, and `cap-memory` accepts the tmux server and launcher in the supervisor's scope. Any agent can therefore kill the supervisor, relay or an operator's attach client, or cap the server to a tiny `MemoryMax`, and D9's bound does not say so."
    fix: "In D9's bound, limit `kill-scope` to a pane or run scope the record lists, never the supervisor's scope or an attach scope. Limit `cap-memory`'s pid to a process in the supervisor's scope that is not the launcher or the tmux server, or to a held run child, and state those limits as the verbs' bound. Extend the D9 criterion: `kill-scope` refuses the supervisor's scope and an attach scope, and `cap-memory` refuses the tmux server's pid and the launcher's pid."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:189
    summary: D6 grants the installed `lym` read and execute without saying whether it is a file or a directory grant. `tools/deploy` installs by rename, so a file grant leaves every newly deployed `lym` unexecutable inside the area, while D8 has in-area daemons exit on the binary-replaced poll and restart from that binary.
    fix: "In D6, grant the installed `lym` through its install directory, read and execute, under D6's own rule that a record rewritten by rename is granted through its directory. In D2, list that directory among the host-side inputs no write grant may touch. Add a `tier1` criterion: after the installed `lym` is replaced by rename, a pane of a running area executes the new binary. The install mechanism is taken from the interactions lens's read of `tools/deploy/main.go` and is unverified here."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:433
    summary: In D14's Stage 1 the Land row still runs `landing.deploy` inside the area, where the installed `lym` is unwritable, so every landing ends stuck on a failed deploy. Stage 1's deploying by hand from a host shell also contradicts D16's and D7's rule that the operator runs lym and git over the hub only from the hub's server.
    fix: "In D14 step 2, state the Land row's Stage 1 behaviour inside an area: it skips the deploy with a notice. State the hand route as a host-shell deploy from a clone outside the hub, made from the repository the area file names. Never let it run from the prime. Add a matching D14 `Review:` line."
  - id: F8
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:56
    summary: D2's list of host-side inputs no write grant may touch is a hand enumeration that misses inputs host code reads or runs. It leaves out D6's own read and execute grants outside the hub (the Claude Code launcher and versions, `~/.gitconfig`, `~/.config/git`, `machine.json`) and the host's `PATH` directories, shell-startup, autostart and systemd-user files, so an area file `write` row on one of them lets an agent plant code the host runs.
    fix: "In D2, replace the enumeration with a rule. A write grant is refused when it lies on, under or above any read or execute grant D6 makes outside the hub, any directory on the supervisor's `PATH`, or `$HOME` itself and its dot-directories other than the hub. Keep the named list as examples under that rule. Extend the D2 criterion: a `write` row on `~/.gitconfig`, `~/.local/bin` and `~/.config/autostart` is each refused at start."
  - id: F9
    severity: MEDIUM
    class: consistency
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:100
    summary: D11 sets git's credential helper through `GIT_CONFIG_COUNT` in "the area's launch environment", but D3's server environment, the one every in-area process inherits, carries no `GIT_CONFIG_*` entries. Git that no agent launch line starts, such as a background pusher, then reads the host's helpers, which are denied, and its HTTPS push fails.
    fix: "In D3's `boot` bullet, add D11's `GIT_CONFIG_COUNT`, `GIT_CONFIG_KEY_<n>` and `GIT_CONFIG_VALUE_<n>` entries to the environment the supervisor builds for the server, and state that reed's scrub keeps them. In D11, say the server environment carries them. Extend the D3 environment criterion to assert them, and extend the D11 criterion: a push by a process started from a pane, not by an agent launch line, authenticates through `lym area git-credential`."
  - id: F10
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:242
    summary: The pseudo-terminal bound rests on whether an area process can inject input into a host shell with `TIOCSTI`, which D6's ioctl grant on `/dev/pts` allows unless the kernel forbids it, and the record states no result or pin for it. Open risks also leaves the `TIOCGPTPEER` alternative to be probed before it is designed, a deferred research question.
    fix: "Add a Constraint recording the observed result and its pin. On Neve's 7.0.0-31, `/proc/sys/dev/tty/legacy_tiocsti` reads `0` and the kernel config has `CONFIG_LEGACY_TIOCSTI` unset, per the bound-breaker lens's run, which is unverified here. In D3, have the kernel check also refuse when `/proc/sys/dev/tty/legacy_tiocsti` reads 1, naming it, and add the refusal to the D3, D15 criterion. Drop the `TIOCGPTPEER` sentence from Open risks, keeping D6's and D16's stated non-claim, unless the writer runs that probe now and records its result."
  - id: F11
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:422
    summary: "D13's bound and rationale rest on the on-branch check proving a commit landed, but D11's token can push to `deploy_branch`, so any agent can push a commit there and record it pending. `lym area deploy` shows the operator only the pending commit before it runs that commit's deploy tooling on the host."
    fix: "In D13's bound, state that a commit on `deploy_branch` is any commit the area's token could push. Have `lym area deploy` show the operator the commits and the diff stat between the last deployed commit (recorded in the area state directory) and the pending one, and ask for confirmation before it runs `deploy`. Add to the D13 criterion that the shown range comes from the deploy clone, never from hub records."
  - id: F12
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:189
    summary: "D6's read and execute grants name the Claude Code launcher and versions but no Codex binary. On Neve `~/.local/bin/codex` resolves to `~/.codex/packages/standalone/releases/<version>/bin/codex`, under `~/.codex`, which nothing grants, so D10's Codex sessions and the D10 Codex criterion cannot run inside an area."
    fix: "In D6's read-and-execute bullet and D2's `lym area init` list, add each engine's launcher and its installed releases, for Codex the `~/.local/bin/codex` link target's release directory under `~/.codex/packages/`, granted read and execute and never `~/.codex` itself, which holds the operator's Codex login. Add that directory to D2's host-side inputs."
  - id: F13
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:588
    summary: Behaviours stated only inside Decisions have no criterion, and one criterion tests an attack D12 made impossible. D3's symlink rule for the supervisor, `lym area stop`, the socket holder and the relay's forwarding file has no criterion, nor does D5's daily time refresh. The D12 criterion links `relay.log` and the hub's slack directory, which D12 moved into the area state directory, which is unwritable inside.
    fix: "Replace the D12 link criterion with: with the hub's forwarding file replaced by a symlink to a file outside the hub, the relay reads nothing through it and that file is unchanged (`tier1`). Add a `tier1` D3 criterion: with a link planted under the hub root at a path `lym area stop` and the supervisor open, neither follows it. Add a `tier1` D5 criterion: the supervisor's refresh, driven through an injected clock, updates the times of the creel root and the hub's creel directory."
  - id: F14
    severity: MEDIUM
    class: decision
    origin: handler
    location: _lym/discussion/decision-record.md:530
    summary: The board entry's Idea asks to rewrite the P7 records, while this run stores the Sketch on T2 and changes no P7 entry, leaving P7's stored ABI 8 record and its parts `area-creel-identity`, `area-seccomp-core`, `area-host-exits` and `area-apparmor-barrier` stale. Only the parent can say what the task is for.
    fix: "For the parent, choose one. (a) Accept the Sketch on T2 as meeting the entry, with the parent folding it into P7 after approval with `lym board upsert --record-file`, re-filing the parts and removing `area-apparmor-barrier`, P7 still parked; the writer then drops the Open risks question. (b) Have the run itself write P7's records, which the parent records as an added decision naming the entries the run may change."
  - id: F15
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md:605
    summary: "`## Notes for the plan writer` carries required changes. The `PATTERN-child-processes` background's Reap paragraph rests on no lym process being a subreaper, which D3 makes false. The `PATTERN-agent-addressing` Across hubs rule reads a hub's repository from its origin remote, which D8 replaces for area hubs. The `PATTERN-lym-files` creel socket sentence changes too. Notes are never a completeness requirement, so the plan may leave those PATTERN backgrounds false."
    fix: "Move the three PATTERN background changes and the `PATTERN-config-layers` sentence out of `## Notes for the plan writer` into a new Decision (D17, `PATTERN backgrounds the area changes`) stating each change, and add a `Review:` acceptance bullet naming D17 and each background file. Keep only the probe hint in the Notes."
  - id: F16
    severity: LOW
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:540
    summary: "Several criteria marked `tier1` need a tmux server or a desktop, which `tier1` lacks under `PATTERN-test-speed`. They are D3 \"lym in a pane finds itself inside\", D5 \"reachable from a pane\", D7 \"`lym reed attach` run\" and the D13 `window` criteria that open Konsole."
    fix: "Mark the D3 (line 540), D5 (line 555) and D7 (line 571) criteria `tier2`. Mark the D13 `window` criteria (lines 591, 592) `tier3`, or name a recorded stand-in for Konsole that keeps them at `tier1`."
  - id: F17
    severity: LOW
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:413
    summary: The Land row records a pending deploy at the local landing while the commit reaches origin later through the background pusher, so a `lym area deploy` run before the push refuses the commit as not on `deploy_branch` with no way forward naming the push.
    fix: "In D13's `deploy` bullet, have `lym area deploy` refuse a commit not yet on the fetched `deploy_branch` with the way forward: wait for the landing's push, then run `lym area deploy` again. Add that refusal to the D13 criterion."
  - id: F18
    severity: LOW
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:465
    summary: D7's bound and D16's host-side rule name only the operator's `git` and VS Code, while other host programs run git over the hub's agent-written `.git/config` outside lym, such as a git-aware shell prompt, Dolphin's git plugin and Kate.
    fix: "In D16, state the host-side rule as: no host program runs git over an area hub, a shell prompt's git status and a file manager's or editor's git integration included. In D7's bound, say the same."
  - id: F19
    severity: LOW
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:492
    summary: Two tool facts the design rests on carry no pin. The Constraint that tmux tries the bus and keeps a refused pane in the server's cgroup says `(measured)` with no source. D8's statement that a pidfd's fdinfo shows `Pid:` as `-1` once its process is gone cites neither a test, a recorded run nor the kernel documentation.
    fix: "In Constraints, cite where the tmux bus result was measured (the study document and its section, or the recorded command and output). Add a Constraint for the pidfd fact citing the kernel's pidfd documentation or a recorded run, with the kernel version it holds from."
---

### [BLOCKING] Turning the area on leaves a live hub's host processes running

**Location:** `_lym/discussion/decision-record.md:75` (D3's start checks, with D7 at line 250 and D3's stop at line 126)

**Issue:** `lym area start` checks the kernel, the file, a live supervisor and the area's own scopes. Nothing looks for the hub's tmux server on the host socket, its dobby, its creel daemon or its relay. The supervisor boots a second server under the area root, and the old server's agents keep the bus, `systemd-run` and other hubs' panes. D7 then refuses every host `lym` verb over the hub, and `lym area stop` signals only pids in area scopes, so lym offers no way to end them. The host creel daemon holds the hub's `daemon.lock`, so in-area clients talk to a host daemon. This contradicts the Goal's "with it on, nothing starts when the area cannot". The interactions and bound-breaker lenses found it independently.

### [BLOCKING] The `window` verb's path can be swapped for a link to a fake hub

**Location:** `_lym/discussion/decision-record.md:405` (D13 `window`, with D7's attach rule at line 262 and D3's symlink rule at line 133)

**Issue:** The supervisor checks that the worktree's canonical parent is the hub root, then hands the path to Konsole and the host attach. The hub root and the area root are writable inside, so an agent can replace `<hub>/wt` after the check with a link to a fake hub under the area root. The attach's canonical cwd then has no area file above it, and the attach runs as today with that fake hub's reed `tmux`, a `CategoryExecutable` key (bound-breaker's read of `internal/reedcli/attach.go` and `internal/reedengine/config.go`). That is agent-chosen code running on the host. D3's `openat2` rule covers opens only, not a working directory handed to another host process.

### [MEDIUM] Gate runs inside an area lose their memory-cap scope

**Location:** `_lym/discussion/decision-record.md:325`

**Issue:** `gaterun.RunTiedChild` runs every tier and build through `proc.RunScopedVia` (`internal/gaterun/child.go:93`). Inside the area, `probeMemoryScope`'s `systemd-run` fails on the refused bus, so `starter` is empty. `runMemoryCapped` then takes `runDataLimited`, and a limit of 0 starts in place (`internal/proc/memorycap_linux.go:172-189`, `:256-258`). D3 keeps `XDG_RUNTIME_DIR`, so the probe still runs. Three lenses found this independently.

### [MEDIUM] Turning the area off while its processes live reopens the host path

**Location:** `_lym/discussion/decision-record.md:304`

**Issue:** D8 drops a registry entry once the area file is gone, so the hub "works as it does today". The area's processes still live, though, and host lym, git and a fresh host server now run over hub state agents wrote. No bound is stated.

### [MEDIUM] `kill-scope` and `cap-memory` reach the supervisor and attach scopes

**Location:** `_lym/discussion/decision-record.md:331`

**Issue:** D3's record lists the supervisor's scope and the attach scopes. `kill-scope` accepts any listed scope, so an agent can kill the supervisor, the relay or the operator's attach client, which Landlock's signal scope otherwise refuses. `cap-memory` accepts the tmux server and the launcher. D9's bound states neither.

### [MEDIUM] The installed `lym` grant does not survive a deploy by rename

**Location:** `_lym/discussion/decision-record.md:189`

**Issue:** D6's own rule says a record that is replaced by rename is granted through its directory, yet "the installed `lym`" is left unspecified. A file grant breaks every in-area daemon restart after a deploy.

### [MEDIUM] D14's Stage 1 leaves the Land row's deploy failing inside the area

**Location:** `_lym/discussion/decision-record.md:433`

**Issue:** Until Stage 2, the Land row runs `landing.deploy` in the area, where it cannot write the installed `lym`. Stage 1's "deploys by hand from a host shell" names no clone, which conflicts with D16's host-side rule.

### [MEDIUM] D2's host-side input list misses inputs the host reads or runs

**Location:** `_lym/discussion/decision-record.md:56`

**Issue:** The list is a hand enumeration. It misses D6's own read and execute grants outside the hub, the supervisor's `PATH` directories, and autostart and shell-startup files. A `write` row there lets an agent persist code the host runs. The interactions and bound-breaker lenses found different members of the same gap, so it is raised once, against the method.

### [MEDIUM] The git credential entries are not in the server environment

**Location:** `_lym/discussion/decision-record.md:100`

**Issue:** D11 puts `GIT_CONFIG_COUNT` in "the area's launch environment", and D3's environment list lacks it. Git started by a process other than an agent launch line reads the host's denied helpers. The walkthrough and interactions lenses both found this.

### [MEDIUM] The pseudo-terminal bound's deciding fact is unpinned, and a probe is deferred

**Location:** `_lym/discussion/decision-record.md:242`

**Issue:** D6 grants ioctl on `/dev/pts`. Whether `TIOCSTI` works decides whether an area process can type into a host shell, and the record records no result. Open risks says the `TIOCGPTPEER` alternative "is to be probed on Neve before it is designed". That is a deferred research question under the rubric.

### [MEDIUM] The deploy bound overstates what the on-branch check proves

**Location:** `_lym/discussion/decision-record.md:422`

**Issue:** D11's token can push to `main`, so "on `deploy_branch`" includes any commit an agent pushed. The operator is shown only the pending commit before its deploy tooling runs on the host.

### [MEDIUM] No Codex binary is granted read and execute

**Location:** `_lym/discussion/decision-record.md:189`

**Issue:** On Neve, `command -v codex` gives `~/.local/bin/codex`, which resolves to `~/.codex/packages/standalone/releases/0.170.0-x86_64-unknown-linux-musl/bin/codex`. D6 grants only the Claude Code launcher and versions, so D10's Codex sessions cannot start in an area. Granting `~/.codex` whole would expose the operator's Codex login.

### [MEDIUM] Decision-only behaviours lack criteria, and one criterion is obsolete

**Location:** `_lym/discussion/decision-record.md:588`

**Issue:** The focus asked about D3's symlink rule and D5's daily refresh. Neither has an acceptance bullet. The D12 link criterion targets files D12 moved out of the area's reach, while the forwarding file, the one area-written input read under the rule, has no bullet.

### [MEDIUM] The P7 records question is for the parent

**Location:** `_lym/discussion/decision-record.md:530`

**Issue:** The entry's Idea reads "Rewrite the P7 records (motif)". The run stores the Sketch on T2 and leaves P7's ABI 8 record and parts stale. The writer correctly put this under Open risks. It is a question about what the task is for, which only the parent settles.

### [MEDIUM] Required PATTERN background changes sit in optional Notes

**Location:** `_lym/discussion/decision-record.md:605`

**Issue:** The spec makes Notes "never a completeness requirement". The PATTERN background edits listed there are what keeps `PATTERN-child-processes` (subreaper), `PATTERN-agent-addressing` (repository source) and `PATTERN-lym-files` (socket placement) true after this design lands. Under completeness-before-leanness they belong in Decisions.

### [LOW] Criteria marked `tier1` need a tmux server or a desktop

**Location:** `_lym/discussion/decision-record.md:540`

**Issue:** Panes and `lym reed attach` need a tmux server (`tier2`). Konsole and window placement need a desktop (`tier3`).

### [LOW] `lym area deploy` before the landing's push has no way forward

**Location:** `_lym/discussion/decision-record.md:413`

**Issue:** The pending deploy is recorded at the local landing, while origin gets the commit later.

### [LOW] The host-side git rule names only `git` and VS Code

**Location:** `_lym/discussion/decision-record.md:465`

**Issue:** Shell prompts and file-manager or editor git integrations also run git over agent-written `.git/config`.

### [LOW] Two tool facts are unpinned

**Location:** `_lym/discussion/decision-record.md:492`

**Issue:** The tmux bus fallback says "(measured)" with no source, and the pidfd `Pid: -1` behaviour has no citation.

## Rejected

- Config keys named in short form in the record (`tmux_conf`, `shell`, `remind_after_min`, `codex.yaml`'s `home`) against `PATTERN-config-key-names`: that entry governs shipped messages, comments, docs and stencils rendered through `configengine`'s key-name helper, not a run's decision record.
- D12's bound and D16's Slack non-claims overlapping: D16 has to name each doc statement the change makes true, which the rubric requires, so the overlap carries a requirement and is not padding.
- Bound-breaker's held claims and interactions' held pairs: no defect.
- `cap-memory` taking an agent-chosen limit: agents can already set any scope limit through the bus today, the area makes no claim of enforcing caps against agents, and F5 covers the pid reach that matters.
