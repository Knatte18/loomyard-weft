```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each decision's mechanism end to end on one concrete case. D2 through D7 miss their purpose, D8 is inconsistent with D6 and D3, and D1 holds only while the tent mark stays set.

**List: each decision, the case used, and whether its purpose is met**
- **D1:** the creel daemon exits on a binary replace, then a tented `lym shuttle run` connects. Met only while the tent mark stays set; it breaks if a tented process clears it (W7).
- **D2:** a task strand T sits in pane `%7` of hub H, a second hub H2 also has a pane `%7`, and H's reed server restarts. Not met (W1).
- **D3, `end`:** T ends its own child C after rewriting C's `paneId` in `reed.json`. Not met (W2).
- **D3, `relaunch replay`:** T rewrites C's stored `cmd` in `reed.json`, and the host runner finds no tenter on its PATH. Not met (W3).
- **D4:** an orch ends a run it parents, and a task strand ends its own child. Only as good as the target resolution in W2, so not met.
- **D5, `start`:** a tented session runs `lym webster`, whose master start is gated, and T sets `NameOverride`/`Parent` in the typed spec. Not met (W4, W5).
- **D6:** a tented session runs `lym gate test`, which resolves a code-run confinement in-process. Not met (W6, through D7).
- **D7:** a launch from the host runner whose `TMUX_TMPDIR` differs from the one reed's server was started under, and a code-run check from inside a tent. Not met (W6, W8).
- **D8:** a session started tented, then the operator turns `shuttle.tenting` off, then the session runs `lym shuttle run`. Inconsistent (W9).
- **D9:** filing the note. Met.

**Findings**

W1. BLOCKING, design, decision-record.md D2.
The identity record that placement rests on has no stated key and no reuse check.
- **Walk:** the daemon walks the peer's ancestry to a pane pid it read from tmux, then reads "that pane's identity record". The record holds "the strand's full name, its pane, its worktree and the strand that started it".
- **Wrong process:** pane ids such as `%7` are per tmux server and start again after a server restart. The record lives in one per-user directory shared by every hub. Nothing says the record is keyed by hub server and pane, or checked against the pane's pid.
- **Result:** a stale record from before a restart, or another hub's `%7`, can name a different strand. The step hands over a pane id that the next step cannot map to one record.
- **Evidence:** decision-record.md D2. `internal/reedengine/state.go:30` (`PaneID`) and `:72` (`Socket`, per server).

W2. BLOCKING, design, decision-record.md D3/D4 (`end`, `relaunch`).
The scope check passes on the identity record, but the action then targets the pane named in `reed.json`, which a tent can write.
- **Walk:** T asks to end C. The broker reads C's identity record, sees starter = T, and passes the check. The stop then goes through shuttle and reed, and reed loads `reed.json` and kills the panes it names (`paneIDs = append(paneIDs, s.PaneID)` from state, then `killStrandPanes(st, paneIDs, …)`).
- **Result:** T has rewritten C's `paneId` to the orch's pane, so the host kills, or for `relaunch` respawns, the orch's pane. D4's scope is bypassed even though D2 bars `reed.json` for placement.
- **Evidence:** `internal/reedengine/strand.go:493-494` and `:890`, `internal/reedengine/state.go:30`.

W3. BLOCKING, design, decision-record.md D3 Bound ("every step of a replayed line runs inside tenter").
On the host runner, `relaunch replay` runs an edited line outside tenter when the runner finds no tenter on its PATH.
- **Walk:** T rewrites C's stored `cmd` and asks for a replay. The runner calls `RevivalWrap`, then `revivalLine`. When `seams.look()` returns "", it logs a Warn and returns the unwrapped line. That line is the tent's edit, and the pane's shell runs it unconfined.
- **Same gap on `start`:** `launchWithTenter` starts the session untented when no tenter is found. The child then has full tmux reach.
- **Why it can happen:** the runner's PATH is the creel daemon's environment, inherited from whoever started the daemon, not the caller's. D3 refuses only when the switch is off, not when tenter is absent.
- **Evidence:** `internal/shuttleengine/tenter.go:173-176` and `:230-233`.

W4. BLOCKING, design, decision-record.md D5 (typed start spec).
A gated run cannot be expressed as a typed spec, yet webster, which Scope routes through the broker, starts its master gated.
- **Walk:** webster's `StartMaster` calls `runner.StartGated(spec, gate)`. `GateEntry` carries a `Gate` (`Gate`/`Forked`/`Final`) and an `Expired func() (bool, error)`, and `Spec.HoldDeferral` is a `func() bool`. None of these can travel in a JSON-lines request, and D5 names no gate field.
- **Result:** the host runner receives no gate, so the run either goes ungated (the review gate is lost) or cannot be started. The same holds for the other `StartGated`/`RunGated`/`AttachGated` callers (loom, seat, weaver, sheddriver).
- **Evidence:** `internal/webstercli/cli.go:187`, `internal/shuttleengine/gate.go:71-105`, `internal/shuttleengine/spec.go:129`.

W5. BLOCKING, design, decision-record.md D5 (spec fields to identity record).
The typed spec takes "the run flags of `shuttleengine.Spec`", and these feed the strand's name and parent.
- **Walk:** reed forms the strand's name, and D2 writes the identity record from it. `strandAddSpec` passes `spec.NameOverride` ("an explicit role segment or full name") and `spec.Parent` verbatim. D5 checks only `Role` against the role grammar and the orch role.
- **Result:** T sets `NameOverride` to an orch-shaped full name and gets a strand whose identity record names an orch. That strand has an orch's broker scope and creel mail authority. T can also set `Parent` to redirect the child's `--parent` mail.
- **Second leak:** `ResumeRunDir` is a path the host reads, the engine's account record, which breaks D5's Bound "the runner reads no file the request names".
- **Evidence:** `internal/shuttleengine/reed.go:46-60`, `internal/shuttleengine/spec.go:99-102` and `:142-149`.

W6. BLOCKING, design, decision-record.md D7 (code-run confinement).
The code-run check has to run from inside the tent, so it cannot place its canaries "from outside the tent".
- **Walk:** a tented session runs `lym gate test`. `gatecli` then calls `codeRunConfinement`, then `shuttleengine.CodeRunConfinement`, in-process, inside the session's tent.
- **Result:** the canary has to be created by this tented process in `/tmp/tmux-<uid>`. A correctly narrow policy grants no write or socket access there, so the canary step fails. Every gate run from a well-configured tented session is then refused or errors.
- **Evidence:** `internal/gatecli/tenting.go:39-40`, `internal/shuttleengine/tenter.go:45-50`.

W7. MEDIUM, design, decision-record.md D1.
The rule that a tent starts no hub daemon reads a mark the tent can clear, so a tented process can take creel's socket while the real daemon is down.
- **Walk:** `spawnDaemon` refuses through `RefuseSpawnOutsideArea`, then `RefuseHubDaemonInTent`, which reads `tenting.Inside()` (the `LYM_TENTED` variable).
- **Result:** in the window after a binary replace, before the dobby tick, a tented process that clears the mark spawns `lym creel daemon` inside its tent. Given a socket grant on creel's directory (open risk 2), that daemon binds `creel.sock`.
- **Consequence:** the dobby tick then finds a daemon answering and starts none. Broker requests and host-side mail go to the in-tent daemon. D1 names no check that the answering daemon runs outside a tent, such as a peer check of the daemon from the client.
- **Evidence:** `internal/creelcli/spawn.go:65-67`, `internal/hubgeom/areaboot.go:147-149`, `internal/tenting/tenting.go:194` (`Inside` reads the env var).

W8. MEDIUM, design, decision-record.md D7 (canary directories and probe).
The canaries go where the launching process's environment points, not where reed's server socket lives, and the probe step names no program that can connect.
- **Walk:** the host runner inherits `TMUX_TMPDIR` from the creel daemon's starter. Reed's server was started under whatever `TMUX_TMPDIR` its own starter had. When the two differ, reed's real socket directory gets no canary.
- **Probe:** D7 says the probe connects "without needing a tmux binary", but the check step runs `sh -c <probe script>` under tenter. A POSIX shell cannot connect to a unix socket, and no in-tent program is named for the connect.
- **Evidence:** `internal/tenting/tenting.go:870-896` (`Check` runs `innerShell` with `probeScript`), `internal/reedengine/socketfile.go:15-25`.

W9. MEDIUM, consistency, decision-record.md D6/D8/D3.
After the operator turns the switch off, a session started tented can neither start a run nor reach reed in-process.
- **Walk:** D6 chooses the broker by the tent mark, which is still set. D3 refuses `start` and `relaunch` while the switch is off. D8 says that with the switch off "no verb asks the broker".
- **Result:** the session's `lym shuttle run` asks the broker and is refused until the session restarts. D8's "nothing changes" is not met for such sessions, and the record names no way forward for this case.
- **Evidence:** decision-record.md D3 (last paragraph), D6, D8.

**Tool calls**
- Read `internal/creelcli/spawn.go:55-85`: the manifest named the spawn wiring but my context lacked the body of `spawnDaemon`, needed to walk D1's in-tent start refusal.

I created no throwaway repository.
