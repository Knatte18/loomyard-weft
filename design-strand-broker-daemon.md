# Serve the strand broker from creel's daemon with detached host runners, and keep the daemon up while tenting is on

`strand-broker-daemon` · Task · feature, creel, reed, loom, webster, process, dobby, shuttle · starting · Worktree-Create

Decision record: [Sketch](decision-strand-broker-daemon.md)

Depends on: [`strand-identity-tent-check`](design-strand-identity-tent-check.md)

Filed from the Sketch `tmux-verbs-outside-tent`.

Takes: the identity records and directory names strand-identity-tent-check lands. D1 but the tented verb's retry: `internal/strandbroker` (new) mounted through `internal/creelcli`'s `daemonOptions` (daemon.go:93-109) the way `Delivery` is (seam.go:32-59), its verbs added to creel's protocol (protocol.go:15-118) and `dispatch` (server.go:389-558), `creelengine` still importing neither reedengine nor shuttleengine (seam_enforcement_test.go); the peer from `readPeer` (peer_linux.go:26) handed across the seam; each dobby tick in `primeTick` (beamcli/dobbyprime.go:54-63) starting creel's daemon through `creelcli.StartHubDaemon` (goclient.go:74-80) when none answers while `shuttle.tenting` is on. D2's placement steps: the caller's pane from peer credentials and pidfd and the pane pids the daemon reads from reed's server, the record found by a scan under the server's socket key matching pane id and live pid, fields parsed through `internal/agentname`, every refusal D2 names. D3 but the client: the closed request set, `end` and `relaunch` resolved from the target's record, reed handed the record's binding as the pane an end kills and the previous pane a relaunch replaces (spawn.go:94-101); reed's reconcile counting a live record-bound pane as tracked (reconcile.go:96-103); reed's resume restoring `paneId` from a live record binding before `planResumeLaunches` (lifecycle.go:195, 814-818); the switch-off and no-tenter refusals. D4 whole. D5 but the tented verb's join: the typed ungated spec and its refusals, the gated kinds `webster`, `loom-step`, `loom-arbiter` and `loom-driver`, the joined running run, the broker run directory with prompt and result, and a hidden detached host runner verb in loomcli resolved through `selfexec.LymBinary`, reaped with `proc.Reap` and registered with `runproc.ChildRecord` under a new runproc role, which runs `websterengine.Run` under webstercli's exported deps, `shedverbs.RunUntilStop` as `driverStep` does (drivewiring.go:420-428), the arbiter's start (shedarbiter/call.go:376), `startLLMDriverArm` (start.go:82), an ungated start after shuttle's attach probe (attach.go:97-241), and the relaunch kinds `replay` through `RevivalWrap`, `account` through shuttleengine's account move (accountrelaunch.go) and `loom-resume` through `resumeParkedDriver` (driverresume.go:103). D8's step here: `start` and `relaunch` refused with the switch off, naming the restart or the host shell. D9: the run files the note.
Delivers: creel's daemon serving `start`, `list`, `end` and `relaunch` to callers placed by kernel and identity record within D4's scope; host runners that hold brokered runs outside every tent and record their outcome, verdict and envelope in the broker run directory; reed's reap and resume sparing and restoring record-bound panes; the dobby restarting creel's daemon while tenting is on; the package docs of creelengine, creelcli and strandbroker; the D9 note in `closed-area`.
Exports: creelengine's broker verbs and broker seam, whose production caller is the daemon's `dispatch` and whose filler is creelcli's `daemonOptions` in this part; strandbroker's handler, whose production caller is creelcli in this part; reedengine's record scan and its end and relaunch given a pane, whose production caller is strandbroker in this part, and the reap and resume record reads, called by reedengine itself in this part; the hidden host runner verb and the runproc role, whose production caller is strandbroker's spawn in this part; webstercli's exported run deps, whose production caller is the host runner in this part; the tenting-gated creel start, whose production caller is beamcli's `primeTick` in this part.

The part changes these packages:

- internal/strandbroker (about 1600 changed lines)
- internal/creelengine (about 550 changed lines)
- internal/creelcli (about 220 changed lines)
- internal/reedengine (about 300 changed lines)
- internal/loomcli (about 350 changed lines)
- internal/webstercli (about 60 changed lines)
- internal/shuttleengine (about 60 changed lines)
- internal/runproc (about 20 changed lines)
- internal/beamcli (about 120 changed lines)
