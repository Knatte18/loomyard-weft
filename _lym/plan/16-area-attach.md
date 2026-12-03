# Card 16 — area-attach

**Create:**
- `plan:internal/areaengine#supervisor.attachScope` -> `func (s *supervisor) attachScope(peer Peer, req Request) Answer`
- `plan:internal/areacli#Attach` -> `func Attach(hubPath, canonicalCwd string) (exitCode int, err error)`
- `plan:internal/areacli#attachClientCmd` -> `func attachClientCmd() *cobra.Command`
- `plan:internal/areaengine#CheckLegacyTIOCSTI` -> `func CheckLegacyTIOCSTI(value string) error`

**Edit:**
- `plan:internal/areaengine_test#TestCheckKernel`
- `plan:internal/areaengine#supervisor.handle`
- `plan:internal/areacli#Command`
- `internal/reedcli#Command`
- `internal/reedcli#reedCLI.attachCmd`
- `plan:internal/areacli_test#TestArea`

**Extends:**
- `internal/areaengine/doc.go`
- `internal/areacli/doc.go`
- `internal/reedcli/doc.go`

**Uses:**
- `internal/areaengine#Restrict`
- `internal/areaengine#ClientEnv`
- `internal/areaengine#Dial`
- `internal/areaengine#ChdirBeneath`
- `internal/proc#StartScope`
- `internal/proc#StopScope`
- `internal/runproc#EndProcess`
- `internal/reedengine#SessionName`
- `plan:internal/areacli#FindAreaHub`

**Intent:** The operator's tmux client of an area hub runs under the area (D6), and `lym reed attach` of an area hub reads no hub config or state before it restricts itself (D6, D7).

reedcli: the reed group's pre-run, for `attach` only, first takes the canonical cwd and asks `areacli.FindAreaHub`, which finds an area hub by `Proc.IsAreaHub` (card 12), so a hub whose area file is gone while a scope lives is found too; when it finds an area hub, the pre-run returns before `lymcwd.Resolve` and the engine wiring, and `attachCmd`'s body calls `areacli.Attach` and exits with its code, never touching `c.eng`.
With no area hub found, attach runs as today.

`Attach`, host side, in order:
refuses a cwd in no worktree whose canonical parent is the hub root, naming the way forward: run it from a worktree directly under the hub root (D7);
refuses an area hub whose area file is gone, naming the way forward: `lym area stop`, then `lym area init` and `lym area start`;
refuses while `/proc/sys/dev/tty/legacy_tiocsti` reads anything but `0`, through the pure judge `CheckLegacyTIOCSTI` of the file's trimmed content, naming the way forward: set `dev.tty.legacy_tiocsti` to `0` as root (Constraints);
takes tmux from the area file's `tmux`, else `PATH`, and the socket `<area root>/tmux-<uid>/<hub key>` from the area root the file's hub derives (`AreaRootPath`), reading nothing under the hub;
dials the supervisor (`Dial`, the peer check) and asks `boot` with the worktree every time, which starts the server, the session and the watchdog under the area when missing, and skips `EnsureSession`, `Status` and the watchdog spawn;
starts `lym area attach-client --hub <hub> --worktree <worktree> --socket <socket> --session <reedengine.SessionName of the worktree>` as its child with the terminal's stdio, working directory `/`, and the environment `ClientEnv` builds from the allow list, never the host shell's;
sends `attach-scope` with the action `wait` and the child's pid on its own connection, and waits.
The supervisor answers once the child has exited and its scope is ended; attach then exits with the child's code.
When the supervisor's socket closes before it answers, attach stops `lym-area-<hub key>-attach-<child pid>.scope` itself (`proc.StopScope`), as `lym area stop` stops the area's scopes, and only then exits.
When that stop fails too, as with no user bus, attach ends the child and every process it can still name in the scope through `runproc.EndProcess`, then exits non-zero naming the way forward: `lym area stop` from a desktop terminal whose session reaches the user bus.
So no process of the scope holds the terminal when a host process gets it back.

`attach-client` (hidden), in the launcher's order: asks `attach-scope` with the action `enter`, which moves the caller into its scope and answers the area's rules and the directory holding the tmux socket;
calls `Restrict` with those rules plus `AccessResolveUnix` on that directory (the client's domain is the server's sibling, so the server's socket was not made in it);
enters the worktree with `ChdirBeneath`, checks the tmux floor and `exec`s `<tmux> -S <socket> attach-session -t =<session>`.
Any refusal or failure exits non-zero with the reason on stderr and runs no client.

`supervisor.attachScope`: `enter` moves only its caller, named by `SO_PEERCRED`, into `lym-area-<hub key>-attach-<pid>.scope` (`StartScope`) and records it as an attach client;
it refuses a caller that carries a seccomp filter, naming the way forward: attach from a terminal whose shell carries no seccomp filter, such as a Konsole window, and a scope that cannot be made is refused with its cause.
`wait` is accepted only from the parent of the pid it names, read from that pid's `/proc/<pid>/stat` behind a pidfd the verb opens first; it then blocks until that pid is recorded as an attach client by its own `enter` or exits, so a `wait` that arrives before the child's `enter` waits for it rather than refusing.
A child that exits without entering is answered at once with its exit, and attach exits with the child's code.
Once the client is recorded, the supervisor watches the client's pidfd, taking `EPOLLIN` or `EPOLLHUP` as its exit (Constraints), stops its scope, drops it from the record and answers.
So a `detach-client -E` command an agent sends runs under the area's ruleset and filter, stays in the client's scope with every orphan of it, and the client's signal to its parent is refused by Landlock's signal scope.
Bound: `enter` moves only the calling process into an attach scope, which `cap-memory` and `kill-scope` never reach (card 15); `attach-client` restricts itself before it runs tmux.

`TestCheckKernel`, tier0, gains rows under 0.05 seconds for `CheckLegacyTIOCSTI`: `0` passes; `1` refuses naming `dev.tty.legacy_tiocsti` and root; an empty value refuses.

`TestArea` gains subtests (D6, D7, D3):
a host-side attach of a cold worktree boots its session and watchdog under the area and runs its client in `lym-area-<hub key>-attach-<pid>.scope` under the area's ruleset and filter, every client thread showing `NoNewPrivs: 1`;
a `detach-client -E` sent to that client runs its command in that scope, where a connect to the session bus fails with `EACCES` and `GH_TOKEN` and `SSH_AUTH_SOCK` set in the attaching shell are absent;
after it exits no process of the scope holds the terminal, also when the supervisor was killed first;
an attach from a shell carrying a seccomp filter refuses naming the way forward (the `legacy_tiocsti` refusal is `TestCheckKernel`'s row);
with the hub's reed config naming a tmux script under the hub, the attach never runs it;
`cap-memory` refuses the `detach-client -E` command's pid and `kill-scope` an attach scope;
the inside test holds for the attach client's command;
a creel daemon of the area hub refuses every verb but `deliver` and `confirm` from an orphan of another area hub's attach-client command posting on an inherited creel socket, from a survivor of another area hub's killed supervisor, and from a pane of an area hub started after the judging hub (D3, D8).

**ImpactSummary:** reedcli's attach gains an area branch taken only under an area hub, ahead of its config read; the supervisor and areacli gain the attach verb and client; attach elsewhere is unchanged.
