# Serve the strand broker from creel's daemon with detached host runners

A session confined to a tent cannot reach reed's tmux server or start shuttle runs outside the tent.
This change adds a strand broker that lets such a session ask the host to act on strands for it.
Creel's daemon already runs outside every tent, one per hub, and a tented session already reaches its socket to post mail,
so the broker is served from there and needs no further grant.

## What changes

- `internal/strandbroker` is new.
  It holds the broker's rules and handler.
  `Decide` and `Place` decide from plain facts and do no I/O;
  `Handler` gathers the facts, calls them and carries out the action.
- `internal/creelengine` gains four verbs on creel's JSON-lines protocol: `start`, `list`, `end` and `relaunch`.
  `dispatch` hands each to a broker seam together with the connection's peer.
  `creelengine` still imports neither `reedengine` nor `shuttleengine`;
  `internal/creelcli` fills the seam from `daemonOptions`, the way it fills `Delivery`.
- The caller is placed by the kernel and by reed's strand identity record, never by a name the caller sends.
  The daemon finds the pane whose process tree holds the peer, reads that pane's pids from reed's server,
  and scans the records for the one whose binding names that pane and its live pid.
  The caller's name, run slug, role and worktree come from that record, parsed through `internal/agentname`.
  A peer in no pane, a pane with no record, a program sender and any caller off Linux are refused every verb.
- Every request acts only within the caller's scope.
  A task strand lists the strands of its own slug, starts strands only in its own pair's worktree,
  and ends or relaunches only strands it started.
  An orch strand lists, ends and relaunches the strands of its own worktree and of every run that worktree parents,
  starts strands in its own worktree, and starts a loom driver in the worktree of a run it parents.
  No caller starts a strand in the orch role.
- `start` takes either a typed spec or a named gated kind.
  The spec carries a closed set of `shuttleengine.Spec` fields; one that sets `NameOverride`, `Parent`, `ResumeRunDir`,
  `ResumeSessionID`, `AllowRawTmux`, `AwaitedShellPrefixes`, `Requires` or another lym-only field is refused.
  The gated kinds are `webster`, `loom-step`, `loom-arbiter` and `loom-driver`.
  A gated start that matches a brokered run still running answers that run's id and starts nothing.
- `relaunch` takes one of `replay`, `account` and `loom-resume`.
  `loom-resume` is admitted only for the run's own driver strand while its record binds a live pane with a matching pid,
  and runs `lym loom resume`'s own checks before it types loom's composed line.
- Each start or relaunch is held by a detached host runner that the daemon spawns outside every tent.
  The runner is a hidden `internal/loomcli` verb in `brokerrun.go`, resolved through `selfexec.LymBinary`,
  reaped with `proc.Reap` and registered under the new `runproc.RoleBrokerRunner`.
  It runs `webstercli.RunAndSync` (webster's run plus the fabric sync), `shedverbs.RunUntilStop`, the arbiter start,
  `startLLMDriverArm`, or an ungated start after shuttle's attach probe, so a run outlives a daemon restart.
  It records the outcome, gate verdict and any envelope in a broker run directory under the per-user lym state directory,
  which no tent can write, so a tent can neither swap a prompt nor forge a verdict.
  The prompt travels as text in the request and reaches the runner as a file there, never in argv.
- `end` and `relaunch` resolve their target from its identity record, never from `reed.json`.
  Reed is handed the record's binding as the pane an end kills and as the previous pane a relaunch replaces.
  Reed's reconcile counts a pane as tracked when a live record binding names it, so its reap spares record-bound panes,
  and reed's resume restores `paneId` from a live record binding before it plans launches.
- `start` and `relaunch` are refused while `shuttle.tenting` is off, and while the runner finds no tenter.
  `shuttleengine.RevivalWrapRequiringTenter` and `Runner.RequireTenter` turn the usual warning
  that runs the session without tenter into an error.
  The refusal names the running lym binary's path, since lym carries tenter in-process.
- While `shuttle.tenting` is on, each dobby tick in `primeTick` starts creel's daemon when none answers
  (`ensureCreelWhileTenting`), so a daemon that exited on a binary replace comes back.
- Package docs of `creelengine`, `creelcli`, `strandbroker`, `reedengine`, `loomcli`, `shuttleengine`, `webstercli`,
  `runproc` and `beamcli`, and `docs/overview.md`, describe the broker.
- `pattern/PATTERN-shuttle-provider-seam.md` adds the broker's `end` to the `RemoveStrand` allowlist.

Without tenting nothing changes: no verb outside a tent asks the broker, and reed is reached in-process as before.

## Design decisions

- Identity records lie per anchor under `lymdirs.ReedIdentityDirName`,
  and the broker's scan filters them by `Socket`, not by a directory per socket key.
- A strand started before this change has no identity record and cannot use the broker until it is started again.
- A `paneId` in `reed.json` that differs from the record is logged and refuses nothing,
  so a task that edits `reed.json` cannot block its orch's `end`.
- Fabric's origin record, which names a run's parent worktree, lies in the run's own `_lym`, which the run's tent can write.
  A task can therefore redirect which orch acts on its own run, and on no other.
- The broker run directory and the identity records are per-worktree state under the per-user lym state directory.
  This departs from `PATTERN-lym-files`, which keeps per-worktree state under the worktree's `.lym`;
  the pattern file should be amended to admit confined per-user state.
  The departure is deliberate: no tent can write that directory.
- Three guard tests are loosened:
  `TestPromptEngineRule` and `TestLaunchSpecLiterals_AreListed` exempt `internal/loomcli/brokerrun.go`,
  because `shuttleSpecOf` copies a spec its caller produced and builds none;
  `TestShuttleStop_RemoveStrandOnlyInAllowedPackages` admits `internal/strandbroker/`,
  because the broker's end removes a strand the stop left listed.
- `webstercli`'s run and sync body is shared between the verb and `RunAndSync`,
  and webster's gate verdict is now recorded for the broker's result.

## To check by hand

- Nothing was run against a real tent, tmux server or tenter:
  start and relaunch a strand of each kind from a tented orch and a tented task strand,
  and check that a refused request names the scope rule.
- Check that a brokered run survives a creel daemon restart and that `list` then answers its recorded result.
- Check that a dobby tick with `shuttle.tenting` on starts creel's daemon after it was stopped.
- The identity and broker run directories need the tent check that guards them in the launch and revival path
  (that check is in the change this one builds on); confirm it covers the broker run directory.
- Follow up on creel's mail placement, which this change leaves alone: creel places a mail sender through the strand name in `reed.json`,
  which a tented session can rewrite to post as another strand, an orch's included;
  the follow-up proposes placing mail senders through the identity record.
  The diff holds no such follow-up; it is still to be filed.
- Check that each guard exemption in `promptengine_enforcement_test.go` and `producers_test.go` is limited to `brokerrun.go`.

## Merge danger

The change reaches creel, reed (reconcile, resume, hold, spawn), shuttle, loom, webster and the dobby tick.
A wrong reconcile or resume could leave panes reaped or relaunched over live ones.

**Door:** two-way
**Blast radius:** strands
