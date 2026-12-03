# Card 11 — area-supervisor

**Create:**
- `plan:internal/areaengine#SuperviseConfig` -> `type SuperviseConfig struct`
- `plan:internal/areaengine#Supervise` -> `func Supervise(ctx context.Context, cfg SuperviseConfig) error`
- `plan:internal/areaengine#supervisor` -> `type supervisor struct`
- `plan:internal/areaengine#supervisor.handle` -> `func (s *supervisor) handle(peer Peer, req Request) Answer`
- `plan:internal/areaengine#supervisor.boot` -> `func (s *supervisor) boot(peer Peer, req Request) Answer`
- `plan:internal/areaengine#supervisor.refreshTimes` -> `func (s *supervisor) refreshTimes(now time.Time) error`
- `plan:internal/areaengine#Launcher` -> `type Launcher struct`
- `plan:internal/areaengine#Launcher.Start` -> `func (l *Launcher) Start(req StartRequest) (int, error)`
- `plan:internal/areaengine#ServeLauncher` -> `func ServeLauncher(conn *net.UnixConn, supervisorPID int) error`
- `plan:internal/areaengine#TestRefreshTimes` -> `func TestRefreshTimes(t *testing.T)`

**Extends:**
- `internal/areaengine/doc.go`

**Uses:**
- `internal/areaengine#Serve`
- `internal/areaengine#WriteRecord`
- `internal/areaengine#Restrict`
- `internal/areaengine#Env`
- `internal/areaengine#Ruleset`
- `internal/areaengine#OpenBeneath`
- `internal/areaengine#DialBeneath`
- `internal/areaengine#ChdirBeneath`

**Intent:** The supervisor and the launcher of D3, the one process tree every area process descends from.

`SuperviseConfig` carries what `lym area supervise` resolves host-side (card 12): the hub root and key, the area state directory, the area root and the run directory it holds there, the loaded area file, the ruleset, the area environment (`Env`), the tmux binary (the file's `tmux`, else `PATH`, never hub config), the lym binary (`selfexec.LymBinary`), the creel root and hub creel directory, and a clock.
`Supervise`, in order:
sets itself child subreaper (`PR_SET_CHILD_SUBREAPER`);
writes the record (its pid and scope, read from its own cgroup);
removes a stale socket file and listens on the supervisor socket in the state directory, mode 0700 directory, so no area process can unlink or replace it (D6);
logs the kernel's ABI and every rule with its rights and source at Info, as `lym area show` prints them (D5);
starts the launcher, `<lym> area exec --supervisor <pid>`, as its child over a socketpair passed as fd 3, with the area environment and never its own, logging the spawn through `internal/logger`, and sends the ruleset as the launcher's first message;
asks the launcher to start the tmux server through `boot`'s server step;
then serves verbs through `Serve` with `handle`'s table (`boot` here; cards 15, 16 and 23 add theirs);
and refreshes once a day, through the clock, the access and modification times of the creel root and the hub's creel directory, so `systemd-tmpfiles`' age cleanup of `/tmp` never removes them (D5).
It reaps every child and adopted orphan (`wait4(-1)`), and returns once no child is left, so it stays while any process of its tree lives and serves dobby and other orphans after the server exits (D3).
A launcher that exits makes every later `boot` refuse naming `lym area stop`, then `lym area start`, from a host shell.

`ServeLauncher` is `lym area exec`'s body: it refuses unless fd 3 is a unix socket whose `SO_PEERCRED` pid is its parent and is `supervisorPID`, so `lym area exec` run alone refuses (D3's criterion), naming the way forward: `lym area start` from a host shell starts the launcher;
then reads the ruleset, calls `Restrict` (no_new_privs, Landlock with TSYNC, the D4 filter with TSYNC) and serves `StartRequest`s: each child starts with the launcher's own environment, in the request's directory entered with `ChdirBeneath` under the hub root, logged and reaped, its pid answered.
So the server, every pane and every session and watchdog `boot` starts carry the one restriction (D3).

`boot` (D3): with no tmux server answering on `<area root>/tmux-<uid>/<hub key>` (connect through `DialBeneath` under the area root), it has the launcher start `<tmux> -f /dev/null -L <hub key> start-server`, chained with `set-option -g exit-empty off` and `set-option -g update-environment ""`; `TMUX_TMPDIR` in the environment puts the socket under the area root.
With a worktree in the request whose canonical parent is the hub root, never a deeper path, it has the launcher run `<lym> area boot-session <worktree>` in that worktree and waits for it; a worktree elsewhere is refused naming the rule and the way forward: run it from a worktree directly under the hub root.
Only the host-side attach (card 16) sends a worktree; reed's in-area boot (card 14) sends none, so no caller waits on `boot-session` while it holds that worktree's reed lock.
It never restricts a new child, so a server booted again while dobby or creel survive shares their domain.
Bound: `boot` takes only a worktree directly under the hub root, so a caller inside can only restart the server the supervisor would start and boot a worktree's session under the area.

`TestRefreshTimes`, tier0, under 0.1 seconds added to one `tier0` run (D5's criterion, an injected clock): over a temp creel root and hub directory with old times, `refreshTimes` at a day past the last refresh updates both directories' times, and at an hour past does nothing.
The supervisor's start, its boot and the launcher's restriction are covered by the tier2 flow test (card 13).

**ImpactSummary:** New supervisor and launcher runtime in areaengine; reached only by card 12's hidden verbs.
