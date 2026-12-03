# Card 13 — area-stop-and-flow

**Create:**
- `plan:internal/areacli#stopCmd` -> `func stopCmd() *cobra.Command`
- `plan:internal/areacli#stop` -> `func stop(hubPath string, callerPID int) error`
- `plan:internal/areacli_test#TestArea` -> `func TestArea(t *testing.T)`

**Edit:**
- `plan:internal/areacli#Command`
- `plan:internal/areacli_test#TestAreaCLI`

**Extends:**
- `internal/areacli/doc.go`

**Uses:**
- `internal/runproc#EndListed`
- `internal/runproc#DecodeRecord`
- `internal/runproc#EndProcess`
- `internal/proc#UnitsWithPrefix`
- `internal/proc#StopScope`
- `internal/areaengine#OpenBeneath`
- `internal/areaengine#Proc.HostProcesses`
- `internal/areaengine#Proc.LockHolder`

**Intent:** `lym area stop` (D3), which D7 exempts, and the tier2 flow test every later area card extends.

`stop` takes its hub from `FindAreaHub`, so it finds a hub whose area file is gone while a scope of its area holds a process (D2), and refuses inside an area as card 12's host-shell verbs do.
It works whether the supervisor is alive or dead and sends it no verb. In order:
1. ends the hub's in-area runs and hub processes: it lists every owner directory of the hub's `runproc` directory and each record file through `OpenBeneath` under the hub root, decodes them with `DecodeRecord`, and ends them with `EndListed`, admitting only a pid whose cgroup is a scope of the area (`IsScopeOf`), never the supervisor or its host-side children, whatever a record names; a link anywhere on those paths fails its open and that record is skipped;
2. lists the units opening with `lym-area-<hub key>` (`UnitsWithPrefix`), keeps those `IsScopeOf` accepts, and stops each (`StopScope`), which ends what step 1 left, the supervisor and its host-side children, and an operator's attach scope;
3. ends the hub's host-side processes outside the area's scopes, found as `start` finds them: the record-named host lym processes through `EndListed` admitting only pids `HostProcesses` reports, those no record names (such as the reed watchdog) through `runproc.EndProcess`, and the creel daemon holding the hub's `daemon.lock` (`LockHolder` of the lock file opened with `OpenBeneath`) through `EndListed` when a record names it and `EndProcess` otherwise;
4. last, runs `<tmux> -S <host tmux dir>/<hub key> kill-server` when a host server answers there, the host tmux dir and tmux found as `start` finds them, so a stop run from a pane of that server ends everything else first.
A step that fails does not stop the later ones; `stop` then exits non-zero naming every failed step.
With no user bus, step 2 fails wrapping `ErrNoUserBus` and the refusal names the way forward: run `lym area stop` again from a desktop terminal, such as a Konsole window, whose session reaches the user bus.
A `runproc` record naming a live host process outside the hub is neither admitted in step 1 (no area scope) nor in step 3 (not under the hub), so `stop` never ends it.
`stop` leaves the area file; once it is gone and no scope holds a process, every registry reader drops the hub (the creel part's `AreaOff`).

`TestAreaCLI` gains a subtest (D3's link criterion, tier1, no area running): with the hub's `runproc` owner directory replaced by a link to a directory outside the hub that holds a record naming a live process the test started outside the hub, `lym area stop` leaves that process alive and the outside directory unchanged.

`TestArea`, tier2, one broad flow over a `hubforge` hub and a built lym, skipping with `t.Skipf` naming the missing Landlock ABI 9 when `LandlockABI` answers below 9, and naming the user bus when `busctl --user` cannot reach the user manager (Constraints).
Its cleanup runs `lym area stop`. Subtests in sequence, each a criterion of the decision record:
- `start` boots the server; a pane process carries the domain (a write outside its grants fails with `EACCES`) and D4's filter (`Seccomp_filters` 1 or more), and every thread of it shows `NoNewPrivs: 1`; `lym area exec` run alone refuses (D1, D3).
- with `GH_TOKEN`, `GITHUB_TOKEN`, `DBUS_SESSION_BUS_ADDRESS`, `XDG_RUNTIME_DIR`, `SSH_AUTH_SOCK` and `ANTHROPIC_API_KEY` exported to `start`, no `/proc/<pid>/environ` of the pane, the launcher, the server or a watchdog holds any of them, and the pane holds `TMPDIR`, `GOTMPDIR`, `TMUX_TMPDIR`, `GOCACHE`, `GOMODCACHE` and the `GIT_CONFIG_*` entries (D3).
- from a pane: a connect to the session bus, a symlink to it, the system bus, an SSH agent socket the test binds and another hub's tmux socket fails with `EACCES`; a datagram to a socket the test binds outside the grants fails with `EACCES`; an abstract connect outside the domain fails; the hub's tmux and creel sockets and the supervisor socket connect (D5).
- from a pane, an unlink of the supervisor socket and a bind at its path both fail, and the supervisor still answers (D3, D6).
- the test process, host-side, sends `boot` through `Dial` with the worktree `<hub>/x/wt` (a `.git` file under `<hub>/x`), and the supervisor refuses it naming the rule (D3, D7).
- a socket the test adds to `connect` is reachable from a pane, and `lym area show` lists every grant with its source (D5).
- inside, a write under `$HOME`, `/tmp` outside the area root, another hub's lym temp root and creel directory, `~/.config/lym` and the host Go caches fails, and the hub, the area's Go caches, the area root and the hub's creel directory are writable (D6).
- with no creel root before `start`, both creel directories exist 0700 after it, and a pane connects to another hub's daemon started afterwards and to a daemon restarted after the area started (D3, D5, D8).
- lym in a pane finds itself inside and its hub key; a host process finds itself outside (D3).
- a pane calling `clone3` with `CLONE_INTO_CGROUP` and a foreign-ABI system call each fail with `ENOSYS`, and every process of the area stays in its scopes (D4); the inside test holds for a pane process and fails for a host process and the supervisor's host-side children.
- a pane process signals a watchdog `boot` started, and still a surviving dobby after the server is booted again (D3).
- killed supervisor with the server running: `start` refuses naming `lym area stop` and starts no second supervisor; a pane still connects to its creel socket; `stop` then `start` leaves one dobby and one creel daemon answering and no process of the old scopes (D3).
- a live supervisor with no server: `start` boots a new server under it (D3, D15).
- a hub running outside an area with its area file written: `start` refuses naming `lym area stop`, as it does for a host dobby started before a deploy replaced the binary by rename, one started from a copy of the binary elsewhere, and the hub's host watchdog; after `stop` none of them, no host tmux server (found under the test's own `TMUX_TMPDIR`) and no creel daemon of the hub lives; `start` then boots with the hub's creel directory holding no socket; a `runproc` record in the hub naming a live host process outside the hub neither refuses `start` nor is ended by `stop` (D3).
- after the installed lym is replaced by rename, a pane executes the new binary (D6).
- a cross-hub post between the area hub and a hub without one is delivered and confirmed both ways, and a pane reads the machine record after a host daemon rewrote it (D6, D8).
Later cards add their subtests to this test.

**ImpactSummary:** Adds the stop verb to the new area module, one tier1 subtest and its one broad tier2 test; no existing code changes.
