```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens: attack every bound, guard and claim the record makes about existing code.

**Claims attacked**
- D3 Bound, "every step of a replayed line runs inside tenter": broken (F1).
- D3, "no request carries a command line": broken through Spec's hook-command fields (part of F2).
- D5, "a typed spec … never a launch line": broken (F2).
- D5 Bound, "the runner reads no file the request names": broken by `ResumeRunDir` (part of F2).
- D2 Rationale, "the per-user state directory, whose write the launch check refuses": broken on this tree (F3).
- D2, "the broker reads the caller's name … only from that pane's identity record": broken by pane reuse (F4).
- D4, "ends or relaunches only strands it started": broken through reed state's pane id (F5).
- D3 `end` of every strand of one run vs D4's started-only rule for a task caller: broken (F10).
- D7 Bound, "a directory-level grant is caught … a socket file that does not exist grants nothing": broken for a socket file that exists (F6).
- D7 Rationale, "a granted socket [is] the only way in": broken by a write grant (F7).
- D7, "the canary is created from outside the tent before every code-run confinement": broken (F8).
- D7, canary directories taken from `TMUX_TMPDIR` as lym's process sees it: breakable (F9).
- D7, the in-tent connect "without needing a tmux binary", and the claim that tenter's start skips a missing socket-file grant: unpinned (F11).
- D6 Bound, "a process that clears the mark … fails on the grant D7 refuses": holds only if D7 holds, so F6–F8 break it. No separate finding.
- D1, "a tented verb that finds no daemon answering retries the connect": does not cover a daemon still on the old binary (F12).
- D1, "needs no grant beyond the one creel's mail needs": held. The creel socket sits under the lymtemp root.
- Constraint, `SO_PEERCRED` pid read in the reader's namespace: held.
- Constraint, `EROFS` only on a regular file, directory or symlink: held.
- Constraint, Landlock ABI 9 and `RESOLVE_UNIX`: held for directory grants.
- D2 Bound, a strand started before this change has no identity record: held.
- D5, the runner outlives a daemon restart: held.

**Findings**

F1 — BLOCKING, design, decision-record.md D3 Bound and D5
Summary: when the host runner finds no tenter, a brokered replay or start runs unconfined.
- Evidence: `RevivalWrap` → `revivalLine` returns the unwrapped line with only a Warn when the switch is on and `seams.look()` finds no tenter (`internal/shuttleengine/tenter.go:173-176`). `launchWithTenter` does the same for a fresh launch (`tenter.go:230-233`).
- Counterexample: tenter is on the operator's PATH (for example `~/.local/bin`) but not on the PATH of the creel daemon the dobby started. A tented task edits its child's stored `cmd` in `reed.json` to `sh -c '<anything>'` and sends `relaunch replay`. The runner composes an unwrapped line, and the pane runs it outside every tent, with tmux reach. A `start` likewise mints an untented session.
- D3's broker refusal checks only that `shuttle.tenting` is on, not that tenter resolves.

F2 — BLOCKING, design, decision-record.md D5 (typed start spec)
Summary: "the run flags of `shuttleengine.Spec`" are unbounded and include fields that undo D4, D2 and D5's own bound.
- `NameOverride` is "an explicit role segment or full name", forwarded verbatim to reed (`internal/shuttleengine/spec.go:144-149`). A caller can mint a strand named like an orch. Host reed then writes that name into the identity record, and D2 makes that record the trust root. This bypasses D5's role-field refusal of the orch role, D4's orch scope, and creel's orch-only program claim (`internal/creelengine/identity.go`, `isOrchName`).
- `Parent` (`spec.go:142-143`) redirects the child's `--parent` mail to any strand.
- `ResumeRunDir` is a run directory whose account record the engine reads (`spec.go:99-102`). That is a file the request names, which breaks D5's Bound.
- `ResumeSessionID` (`spec.go:94-98`) takes over any existing session, the orch's included.
- `ContextAfterCompaction` and `TurnHookCommand` are shell commands (`spec.go`, the fields after `SkillLoadTimeout`). They run in the hook shell inside tenter, but they contradict D3's "no request … carries a command line".

F3 — BLOCKING, design, decision-record.md D2 Rationale
Summary: the identity record's integrity rests on a launch check that does not exist on this tree.
- `guardedPaths` holds the engine's paths, lym's install directory, Bolt's config and scratch directories, gate prebuilts and git program paths. It holds no per-user lym state directory (`internal/shuttleengine/tenter.go:279-315`).
- The refusal the record cites belongs to `tenter-placeholders-state-probe`. That task has no status, Scope puts it Out, and this task's `depends_on` is empty (board get output).
- Counterexample: a hub policy with a write grant over `~/.local/state` (or wherever `standalonestate.UserStateDir` lies) passes today's check. A tent writes an identity record naming an orch for its own pane and gets orch scope from the broker.

F4 — BLOCKING, design, decision-record.md D2
Summary: the identity record's key and its freshness check are unstated, so a record can name the wrong process.
- D2 stores "its pane", and the broker maps peer → pane → record.
- Tmux pane ids (`%N`) are per server and restart after a server restart. Every hub's server reuses the same ids, and the record lives in one per-user directory shared by every hub.
- Counterexample: reed's server restarts, and a strand that is not replayed (dropped, or failing replay) leaves its record. A new strand's pane reuses that `%N`, and between pane creation and reed's write of the new record, its process is placed as the old strand.
- The same collision happens across hubs if the key is the pane id alone. The record states no binding to the server socket and pane pid that the daemon could verify.

F5 — BLOCKING, design, decision-record.md D4 with D3 `end` and `relaunch`
Summary: the started-only scope is checked on the identity record, but the act targets reed state's `paneId`, which a tent can write.
- Evidence: `Strand.PaneID` lives in `reed.json` (`internal/reedengine/state.go:30`). Removal collects `s.PaneID` from the loaded state (`internal/reedengine/strand.go:493-494`). `killStrandPanes` filters only to panes of the worktree's own session (`strand.go:812-821`). `RelaunchStrand` relaunches the stored `Cmd`/`ResumeCmd` (`internal/reedengine/hold.go:112-116`).
- Counterexample: a task strand rewrites its own child's `paneId` in its worktree's `reed.json` to the loom driver's pane, which shares the session. It then sends `end` (or `relaunch`) for its child. The broker's scope check passes, and host reed kills or respawns the driver's pane.
- D2 bans `reed.json` only for placement. D3, D4 and D5 never say that the act's target is checked against the identity record.

F6 — BLOCKING, design, decision-record.md D7 Bound
Summary: a grant naming reed's existing socket file passes the canary check and reaches the server.
- tenter grants `connect` per path (tenter `internal/grants/grants.go:25`). The trial shows that "the granted socket file" connects (`docs/research/platform/landlock-trials-2026-12.md` §2 table).
- The canaries are new sockets beside reed's, so a probe of them never tests the granted file. D7's Bound covers only a socket file that does not exist at the check.

F7 — BLOCKING, design, decision-record.md D7 Rationale ("a granted socket the only way in") and D2 (pane pids from reed's server)
Summary: a write grant on a tmux socket directory lets the tent replace reed's socket with its own.
- tenter's `write` is `HandledAccess &^ AccessResolveUnix &^ AccessExecute`, which keeps remove-file and make-socket (`grants.go:22`). The trial shows a domain may connect to "a socket the child bound itself, in no grant" (§2).
- Counterexample: a policy grants write on `/tmp` with `TMUX_TMPDIR` unset. The tent removes `/tmp/tmux-<uid>/<reed key>` and binds its own listener. Host reed, the creel daemon and the broker connect to that impostor. It answers `list-panes` with pane pids that place the tent's process in the orch's pane, and it receives the host's launch lines.
- D7's probe tests connect only, so it passes.

F8 — BLOCKING, design, decision-record.md D7 (code-run confinement)
Summary: for a code-run confinement inside a tent, no outside process exists to create the canary.
- `CodeRunConfinement` runs in-process in `lym gate test` (`internal/gatecli/tenting.go:40`). It also runs through `hubgeom.CodeRunConfiner` in drift, harden, and the webster and loom rename checks (grep output). All of these run inside a tented session.
- A correct policy denies the tent write or socket rights on `/tmp/tmux-<uid>`, so canary creation fails, and every gate run in a tented session is refused or errors.
- If the canary is bound inside the tent, the nested tenter's reach of a socket made in its outer domain is unmeasured (trial §2: "Whether a nested domain reaches a socket made in its outer domain is therefore unmeasured").

F9 — MEDIUM, design, decision-record.md D7 (canary directories)
Summary: the canaries follow the checking process's `TMUX_TMPDIR`, not the directory reed's server listens in.
- reed resolves its socket directory from the environment of the process that started the server (`internal/reedengine/socketfile.go:15-25`). The host runner inherits the creel daemon's environment, which came from the dobby.
- A reed server started under another `TMUX_TMPDIR`, such as one set in the operator's shell, sits in a directory no canary probes. A grant on that directory is missed.

F10 — MEDIUM, consistency, decision-record.md D3 `end` vs D4
Summary: `end` of "every strand of one run … removing the run's tmux session as teardown does" lets a task caller remove its run's session.
- That session holds strands the task did not start, such as the loom driver and dobby-started producers. This contradicts D4's "ends … only strands it started".

F11 — MEDIUM, design, decision-record.md D7 (unpinned tool facts)
Summary: two tool facts are stated with no observed result or pin.
- "A grant on one socket file that does not exist at the check is skipped by tenter's start and grants nothing" has no pin. tenter `cli/doc.go:29` speaks of read-only paths under `missing: skip`, not of grants.
- "The probe inside the tent tries a connect … without needing a tmux binary" names no mechanism. The check runs `probeScript`, a POSIX `sh` script (`internal/tenting/tenting.go`, `probeScript`), and `sh` cannot connect to a unix socket.

F12 — LOW, design, decision-record.md D1
Summary: a daemon still on the old binary answers a broker verb with an unknown-verb error, not a connect failure, so "retries the connect under its keep-warm cap" does not cover it.
- The window lasts until creel's once-a-second binary check exits the daemon and a dobby tick restarts it. The dobby backs off to a minute while idle (`internal/dobbyengine/doc.go`; daemon-wakeups background, dobby loop).

Tool calls:
1. grep of `killStrandPanes` and `RelaunchStrand` in `internal/reedengine`: to check whether pane kill and relaunch are bounded to the worktree's session and use the stored `Cmd`. The manifest had only the `RemoveStrand` line hits.

No throwaway repositories created.
