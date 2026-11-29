---
verdict: BLOCKING
findings:
  - id: F35
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:53
    summary: "D2's one shortcut target cannot hold the snippet it describes. The `wsl -d Ubuntu -u root --` prefix, a 64-hex token and a 64-hex digest take about 155 characters before the handshake version, install directory, candidates and the bash logic of lines 56-63 (probe, previous-binary fallback, key wait, `/dev/tcp` fetch loop, `sha256sum`, rename, exec with the pairing on stdin). The Windows shortcut dialog's Target field holds about 260 characters (MAX_PATH), and D2 neither states the target's length nor pins the limit, so the operator's one command fails at the paste."
    fix: "In D2's Evidence, record the Windows shortcut Target limit with its source; it is unverified here, since Neve has no Windows to check it on. Then restructure the target so it fits. One way: the target keeps the token and digest in compact form plus a short loader that fetches the full snippet from the listener by its digest, checks it with `sha256sum` and runs it with the token on stdin, so the token never travels. Record the rendered loader's measured length. If no form fits, ask the parent through creel whether the one command may be pasted once into a PowerShell or WSL window to write a root-only start script, leaving the shortcut a short fixed target, and record the answer as a parent decision. Add a D2 tier0 criterion: the target `lym gate farm pair` renders stays under the limit for a pairing with the longest candidate list."
  - id: F36
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    carries: F6
    location: _lym/discussion/decision-record.md:217
    summary: "D11's Bound says the code closes network reach beyond loopback, but a network namespace does not isolate filesystem unix sockets, and the run's mount namespace is a copy of the server's. A run can still reach the WSL init interop sockets under `/run/WSL`, which D9 leaves unprobed as unverified, and WSLg's X11 and PulseAudio sockets under `/mnt/wslg` and `/tmp/.X11-unix`, whose clipboard bridges to Windows. That breaks the Goal's 'nothing of the code leaves Septim's WSL2' and the board's 'no Windows program started from a run'. D19 does not set `guiApplications=false`, and no probe checks WSLg."
    fix: "In D11, state that the runner's mount namespace, once made private (F37), mounts an empty tmpfs over `/run/WSL`, `/mnt/wslg` and `/tmp`, which holds WSLg's `.X11-unix` link, and over `/var/tmp` and `/dev/shm`. A run then sees no filesystem socket that reaches Windows and no disk-backed writable path, which also makes the declared `PATTERN-gate-farm` text 'a run stays in RAM' hold. Keep the masked paths as one named list the probes' injected set can replace. Rewrite D11's Bound to say that a network namespace leaves filesystem unix sockets reachable and that the masks close them. In D19, add `guiApplications=false` to the `.wslconfig` list. In D9, refuse a start when `/mnt/wslg` is mounted, through the injected probe paths. Add a tier1 criterion: in a farm run, a command cannot connect to a unix socket the test creates at an injected masked path, and it sees those paths empty. WSLg's socket paths and its clipboard bridge come from WSL's documentation and were not checked on Septim; the masks hold either way."
  - id: F37
    severity: BLOCKING
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:200
    summary: "D11 starts the runner with `CLONE_NEWNS` as a clone flag, and the runner mounts a fresh `/proc`. Go marks `/` `MS_REC|MS_PRIVATE` only for `Unshareflags` (`syscall/exec_linux.go:468-474` in Neve's go1.26.8), and under systemd `/` and `/proc` are shared (`findmnt -no PROPAGATION` printed `shared` for both on Neve). So the run's `/proc` mount propagates into the server's namespace and overmounts its `/proc`. The Constraint's pin runs `unshare(1)`, which makes mounts private on its own, and the non-root test mode creates the mount namespace inside a user namespace, where shared mounts turn slave. No test or pin sees the root path."
    fix: "In D11, state that the runner's mount namespace is made recursively private before any mount. Either the server sets `CLONE_NEWNS` through `Unshareflags`, which Go follows with that remount, while `CLONE_NEWPID` and `CLONE_NEWNET` stay clone flags; or the runner mounts `/` with `MS_REC|MS_PRIVATE` first. The same step covers D9's namespace probe. Add the `findmnt` output and the Go source lines as Evidence. In the Constraints, add the private remount to the steps the non-root mode leaves untested. Add a Review criterion: the runner makes its mount namespace private before it mounts `/proc`."
  - id: F38
    severity: BLOCKING
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:154
    summary: "D8 has the caller send its `GOROOT`, on the ground that a Go distribution is self-contained (line 166). Neve's `GOROOT` is Ubuntu's `golang-1.26-go` at `/usr/lib/go-1.26`, and its `src`, `lib`, `api`, `misc` and `test` are relative symlinks into `../../share/go-1.26/` (77 MB unresolved, 264 MB resolved). Sent as it stands, the farm gets dangling links and no standard library source. Its hello then reports go1.26.8 present, every farm build fails, and the failures come back as failed tiers: a false red on every farm run."
    fix: "In D8, state that the caller sends its `GOROOT` with symbolic links resolved, each link's target content in its place, and that the server keeps the result under the Go directory by version. Replace the rationale's 'self-contained' with this Evidence: `ls -la /usr/lib/go-1.26` shows the five relative links, `dpkg -S /usr/lib/go-1.26/bin/go` prints `golang-1.26-go`, `du -shL` prints 264M, and `file` prints 'statically linked' for `bin/go`, `compile`, `link`, `cgo` and `vet`. Extend the D8 tier1 criterion: a `GOROOT` whose `src` is a relative link outside it is sent, and the next farm run builds with it."
  - id: F39
    severity: BLOCKING
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:181
    summary: "D10 has the server mount its own `size=16g` tmpfs at `/srv/lf`, but the mount outlives the server. D7's re-exec and the restart after a killed server (line 189) meet a RAM root that is still mounted. A second mount stacks over the first and hides the old cache, prebuilt binaries and leftover run directories, which keep their RAM while the sweep sees an empty root. With no swap, each such restart leaks up to the cache bound, against the 24 GB budget D10 and the Open risks size against."
    fix: "In D10, state that a server start that finds a tmpfs already mounted at the RAM root reuses it, setting its size again with a remount, and does not mount a second one. The start-time sweep then runs over that mount once the server holds its lock. Add the case to the D10 tier1 criterion through the RAM root seam: a start that finds the root already mounted keeps one mount, and sweeps the leftover run directory in it."
  - id: F40
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    carries: F12
    location: _lym/discussion/decision-record.md:279
    summary: "D15 now reads the local queue from the pool's priority tickets of equal or higher priority, but `queueTicket` gives a `PriorityOther` waiter no ticket (`internal/gateslot/priority.go:73-77`), and `PriorityOther` is every call outside the card, batch and lock-holder keys. For the commonest priority the chooser counts no equal-priority waiter, underestimates the local wait and leans local. `Holder` carries `Tier` and `Started` but no gate key (`internal/gateslot/pool.go:74-93`), so the per-gate-key median D15 claims for local holders always falls back to the tier-wide figure."
    fix: "In D15, state that every waiter, `PriorityOther` included, holds a ticket carrying its tier and gate key while it waits. A rank-0 ticket outranks nobody, since `outranked` skips every ticket whose rank is at or below the asker's. Also state that `Holder` gains the gate key. Extend the D15 tier0 row with an Other-priority call behind Other-priority waiters."
  - id: F41
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    carries: F8
    location: _lym/discussion/decision-record.md:228
    summary: "D12's split of the attempt between the two ends is still incomplete. The caller renders with the farm's `tree` as the worktree root and rewrites each `dir` under `tree`, but the caller-side readers resolve those dirs on the caller: `emptyTierFailure` (`modulePathOf`, `holdsTierTest`), `noTestNotice` and the record's `RunDir` (`internal/gatecli/tierrun.go:205-219`, `:679`, `:776-806`). There `modulePathOf` returns empty, so the 'ran no test, lacks its tag' failure never fires on a farm run. The runner also runs the guards from settings the call reads from the caller's hub config (`internal/gatecli/run.go:97-98`; `tierrun.go:629-651`), and no decision sends them, so the farm's guards cannot equal the caller's."
    fix: "In D12, state that the caller keeps its own invocation dirs for `emptyTierFailure`, `noTestNotice` and the record's `RunDir`, and rewrites only the copy it sends. Also state that the caller sends, with the rendered commands, the guard settings the attempt reads from the call: `gate.busy_quit_sec`, `gate.memory_quit_mb`, the sample period, and whether the watchdog and memory guard are on for the call (the watchdog is off for `-bench` or `-fuzz`). Add the guard settings to what travels in the declared `PATTERN-gate-farm` text, in the record's PATTERN changes. Extend the D12 parity criterion: a farm run of a package whose command lacks its tier tag fails as it does locally."
  - id: F42
    severity: LOW
    class: consistency
    origin: lens:bound-breaker
    carries: F31
    location: _lym/discussion/decision-record.md:209
    summary: "D11 says the server and runner never log paths of the tree, but it changes only the tier command's spawn line. The prebuild code that moves into `internal/gaterun` logs its spawn with args `-C <tree root>` and `-o <binary>` (`internal/gatecli/prebuild.go:119`)."
    fix: "In D11, state that in runner mode every spawn line of `internal/gaterun` names the tier alone, the prebuild's `go build` spawn line included."
prior:
  - id: F1
    status: resolved
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: open
    answer: "The fixer dropped the interop-socket probe because nothing shows `[interop] enabled=false` removes the `/run/WSL` sockets. Masking those paths in the run's mount namespace closes them without that fact, and it also closes the WSLg sockets the probes miss, so the finding is carried as F36."
  - id: F7
    status: resolved
  - id: F8
    status: open
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: open
  - id: F13
    status: resolved
  - id: F14
    status: resolved
  - id: F15
    status: resolved
  - id: F16
    status: resolved
  - id: F17
    status: resolved
  - id: F18
    status: resolved
  - id: F19
    status: resolved
  - id: F20
    status: resolved
  - id: F21
    status: resolved
  - id: F22
    status: resolved
  - id: F23
    status: resolved
  - id: F24
    status: resolved
  - id: F25
    status: resolved
  - id: F26
    status: resolved
  - id: F27
    status: resolved
  - id: F28
    status: resolved
  - id: F29
    status: resolved
  - id: F30
    status: resolved
  - id: F31
    status: open
  - id: F32
    status: resolved
  - id: F33
    status: resolved
  - id: F34
    status: resolved
---

### [BLOCKING] The shortcut target cannot hold the bootstrap snippet

**Location:** `_lym/discussion/decision-record.md:53`

**Issue:** D2 puts the whole bootstrap into one target the operator pastes into a Windows shortcut.
The fixed parts alone take about 155 characters, and the logic of lines 56–63 takes hundreds more, while the shortcut dialog's Target field holds about 260.
D2 states no length and pins no limit, so the operator decision's one command breaks at its first step.
The Windows limit is not verified from Neve.
The bound-breaker and walkthrough lenses raised this independently.

### [BLOCKING] Filesystem unix sockets reach Windows from a loopback-only run

**Location:** `_lym/discussion/decision-record.md:217`

**Issue:** This finding carries F6.
A network namespace does not isolate filesystem unix sockets, and the run's mount namespace copies the server's mounts.
Through them a run can reach WSL init's interop sockets and WSLg's X11 and PulseAudio sockets, whose clipboard bridges to Windows.
D11's Bound claims network reach is closed, and the Goal claims nothing leaves WSL2.
Masking the paths in the run's mount namespace closes the channel without the unverified fact the fixer gave for skipping the interop probe.
It also covers the bound-breaker's note that `/tmp` and `/var/tmp` sit on WSL2's disk, against the declared "a run stays in RAM".

### [BLOCKING] The runner's /proc mount propagates to the server

**Location:** `_lym/discussion/decision-record.md:200`

**Issue:** Go remounts `/` private only for `Unshareflags`, and `/` is shared under systemd.
A `CLONE_NEWNS` clone flag followed by a `/proc` mount therefore overmounts the server's `/proc`.
The `unshare(1)` pin and the non-root test mode both hide this step, so no planned test can see it.
The walkthrough lens rated it BLOCKING and the bound-breaker lens MEDIUM.
It is kept at BLOCKING because the failure is silent in every planned test and breaks the server on its first run.

### [BLOCKING] A distro-packaged GOROOT arrives with dangling links

**Location:** `_lym/discussion/decision-record.md:154`

**Issue:** Neve's `GOROOT` keeps its standard library source behind relative symlinks outside the directory, as `ls -la` shows.
Sending it unresolved gives the farm a toolchain that reports the right version and builds nothing, so every farm run returns a failed tier.
That is a false red the Goal rules out.
Both the walkthrough and bound-breaker lenses raised it, at MEDIUM.
It is kept at BLOCKING for the false red.

### [BLOCKING] A second RAM root mount stacks over a live one

**Location:** `_lym/discussion/decision-record.md:181`

**Issue:** The tmpfs the server mounts outlives the server.
A re-exec or a restart after a kill that mounts again hides the old root's contents from the sweep, while their RAM stays in use.
With no swap, the hidden content shrinks the 24 GB budget every time.

### [MEDIUM] Other-priority waiters hold no ticket for the local queue

**Location:** `_lym/discussion/decision-record.md:279`

**Issue:** This finding carries F12.
The fix moved D15 onto the priority tickets, but `queueTicket` returns nil for `PriorityOther`.
So the commonest waiters stay invisible to the chooser, and `Holder` lacks the gate key D15's per-key median needs.
Three lenses raised it.

### [MEDIUM] The attempt split leaves caller checks on farm paths and the guards without settings

**Location:** `_lym/discussion/decision-record.md:228`

**Issue:** This finding carries F8.
The caller's post-run checks resolve the rewritten farm dirs on the caller, so the empty-tier failure never fires for a farm run, and `RunDir` records a farm path.
The guard thresholds and switches come from the caller's hub config, which nothing sends to the runner.

### [LOW] The prebuild spawn line still logs tree paths

**Location:** `_lym/discussion/decision-record.md:209`

**Issue:** This finding carries F31.
D11's never-paths rule changed only the tier command's spawn line.
The prebuild spawn line that moves with the attempt code logs `-C` and `-o` paths under the tree.

## Rejected

Each item below is a new finding below BLOCKING, which an incremental round does not raise, unless its reason says otherwise.

- Lock dropped across D7's re-exec, so the handoff carries one pairing (bound-breaker 6, interactions F-d): LOW. The lock still keeps a single instance.
- Build id changes on every deployed commit, forcing a swap per deploy (bound-breaker 7, walkthrough F-W5): LOW. It is a cost bound, not a broken one.
- Mixed-host calls drop out of `longWait`'s per-host figure (bound-breaker 9, existing-paths F-F): LOW. It costs cache money only, which is `chooseCap`'s stated bound. It follows from F13's proposed fix.
- `go.sum` names modules the build never needs (bound-breaker 10): LOW.
- A port change needs the shortcut re-pasted, and the D3 criterion names a case D6 never produces (bound-breaker 11, interactions F-e): LOW.
- The probes run only at start (bound-breaker 12): LOW.
- `/tmp` and `/var/tmp` on WSL2's disk (bound-breaker 13): folded into F36's masks, not kept on its own.
- Stray files a farm attempt reported are lost on the local rerun (bound-breaker 14, walkthrough F-W7, interactions F-f): LOW.
- A local rerun's record loses its own lease wait (existing-paths F-D): LOW.
- The prebuilt store sits in the per-run pool sibling (existing-paths F-C): MEDIUM. D12 already states the binaries are kept in the RAM root by content hash, so the plan places the store from the record's own words.
- A Neve machine override of `gate.tier_parallel` sets the farm's `-p` (existing-paths F-G): LOW.
- A gate call is checked only by protocol version, not by build id (interactions F-a): MEDIUM.
- The frozen hello carries unfrozen provisioning fields (interactions F-b): MEDIUM.
- The staged update binary is missing from D11's install-directory list (interactions F-g): LOW.
- The order of the lymtemp root and the uid drop is unstated (interactions F-h): LOW. Lymtemp's ownership check refuses the wrong order at once.
