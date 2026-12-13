```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens, covering every function and branch the diff adds or changes, each run with one concrete case.

**Cases run**
- `shuttleengines.InProcessReed`, mark "1": returns nil and a wrapped `ErrNoBrokerRequest` with "&lt;what&gt; reaches reed's tmux server; run the verb from a host shell, outside the tent". With an empty mark it returns `reedengine.New`. Correct.
- `battencli.taskReed`, LoadConfig error / geometry error / inside a tent: each error comes back, and `reed` is nil on refusal. At all five sites the callers return before using it. ReviveStrands still gets `reedGeom` for `SetRevival` and `NewRunner` (wire.go:1366-1383). Correct.
- `adoptcli.primeReed` inside a tent: `reedErr` is held and returned by `Mark` (check.go:429, 458-461). The check's gate and notice run as before. Correct, unchanged in kind.
- `areacli.bootSession`: the supervisor's launcher starts it with no Session start, so no tent mark is set and it builds the engine. A tented caller is refused after the area and worktree checks, which only read. Correct.
- `hubgeom.reviveWorktree` inside a tent: refuses. `reviveEarlierWorktrees` logs and skips a failed Revive (revive.go). This path is reached only by an in-process engine on the host. Correct.
- `reedcli.wireLocation` inside a tent: refuses. Its callers are the pre-run (host branch only), `detach` (the pre-run already refuses it in a tent), and `DownWorktree` (hub stop, dobby's CloseParked). It does not refuse too widely. The wording is a NIT, below.
- `pairteardown.reedEngine` inside a tent: on the normal path, `EndSession` → `waitQuiet` → `probeQuiet` refuses first, before any effect. On the skipped path and in `EndForCancel` it refuses late (findings 3 and 4).
- `tendercli.newShuttlePair` inside a tent: a task pair's refusal comes back from `HubDeps`. The prime's refusal is turned into a Warn (finding 1).
- `creelcli.HubStrands` inside a tent: the slack pane check takes it as `StrandsErr`. `orchcli.callerStrand` drops it (`strands, _ :=`), but `rc-on` is refused at orch's pre-run in a tent, so that path is never reached. Correct.
- `orchcli.wireHostCLI`, `BeamUp`, `BeamDown` inside a tent: refuse before `wireCLI` reads anything. `BeamUpWorktree` refuses through `BeamUp`. Correct at the function. Some callers downgrade it or act first (findings 2, 5 and 6).
- `loomcli.loomPreRun` inside a tent: refuses before the status-file check and `reed.Up`. The group pre-run and arm run before it (finding 7).

**Findings**

1. MEDIUM, design, `internal/tendercli/deps.go:85-93`. Inside a tent, in a hub with no task pairs, the prime's `InProcessReed` refusal becomes the Warn "the prime does not wire, so its sessions are not listed", and `Deps.Prime` stays nil. `tenderengine.Status` then leaves out the prime's scope (resume.go:730), and `resumePair("")` returns nil (resume.go:427-430). So `lym tender status`, `pause` and `resume` from a tent report or act as if the prime had no sessions, instead of refusing with the host shell named. Evidence: tendercli/deps.go:87-90, tenderengine/resume.go:730.
2. MEDIUM, design, `internal/beamcli/hubstop.go:89-95`. `lym beam stop --all` from a tent spawns the detached stop and answers ok with `detached_pid`. Every new refusal (DownWorktree, BeamDown, tender HubDeps) lands only in the detached process's `Failures` and log, with its stdout nil, so the caller never sees the host-shell way forward. In a hub with no pairs, `PauseHub` still writes and later lifts a pause entry (finding 1). Evidence: hubstop.go:89-95, 233-238, 254-262.
3. LOW, design, `internal/pairteardown/cancel.go:93-123`. In a tent, `EndForCancel` ends the run's registered processes under the write locks and the drift capture before `stopPairStrands` reaches `reedEngine` and refuses. The refusal fires after a partial effect. A rerun from the host completes the cancel. Evidence: cancel.go:77-81, 116-123, 242.
4. LOW, design, `internal/pairteardown/teardown.go:316-366`. In a tent, when `driverChecksSkipped` holds (ended, paused, done or owned elsewhere), `EndSession` skips `waitQuiet`. It runs `endOwnedBeforeSession`, `killCapture` and `seizeLoop`/`killLoop`, then `endReedSession` refuses. The pid file is put back, but processes and the loop are already ended. Evidence: teardown.go:322-333, 340-366; reedsession.go:88.
5. LOW, design, `internal/adoptcli/adopt.go:386-391`. `runBeamSteps` turns a tented BeamUp refusal into a warning whose way forward is "run `lym beam start root`". From the same tent that command refuses again. The host shell is named only in the wrapped inner error. Evidence: adopt.go:390.
6. LOW, design, `internal/beamcli/cli.go:420-428`. `lym beam start` runs `hubreconcile.Ensure`, which writes, before `orchcli.BeamUp` refuses inside a tent. The new check fires after a write. Evidence: beamcli/cli.go:420-425.
7. LOW, design, `internal/loomcli/cli.go:~300-320`. For `lym loom run`, the group pre-run (`hubgeom.ReconcileBeforeLoad` where it applies) and `c.arm`, which wires the in-process engine and runner, both run before `loomPreRun`'s tent check. The check is first in the hook, not first in the verb. Evidence: loomcli/cli.go:300, 318; arm.go:577-580.
8. NIT, consistency, `internal/reedcli/cli.go:145`. `wireLocation`'s `what` yields "the worktree's in-process reed engine reaches reed's tmux server", which names no operation. A caller such as `DownWorktree` (the hub stop, the dobby's CloseParked) gets a refusal that does not say what was refused. Evidence: reedcli/cli.go:145, up.go:119-123.

Tool calls:
- `sed internal/battencli/wire.go:1355-1392`: to check that the refactored ReviveStrands still binds `reedGeom` for `SetRevival` and `NewRunner`. The diff piece showed only the changed hunk.

No throwaway repository was created.
