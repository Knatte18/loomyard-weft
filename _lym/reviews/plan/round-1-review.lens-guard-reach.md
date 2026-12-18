```yaml
lens: guard-reach
outcome: reported
```

**guard-reach: whether each guard, refusal or branch a card adds can be reached**

**Per guard:**
- Card 1, `lowestFreePort` / `parkedWayForward` refusal: reachable once every port in the range is pinned or parked.
- Card 1, key-change branch in `Approve`: reachable through a token whose key differs, on a farm-user machine.
- Card 1, `parkFreed` conditions, including the earlier build's entry with no boot: reachable.
- Card 1, empty `BootIDFile` or `SetupRecordDir`: reachable only on a hand-built `Dirs`. This is a test seam, so it is no finding.
- Card 2, `KeyLines` refusal of a peer with no public key: reachable through a policy file an earlier build wrote, before `SyncPolicy` runs.
- Card 2, `KeyLines` refusal of a key or name that does not parse: reachable only if the record holds a bad key. The offer path parses keys, so it is effectively a defensive branch; no finding.
- Card 3, `runKeysMode` "user is not lymfarm → print nothing": not reachable from sshd. sshd calls the command only inside `Match User lymfarm`, and the wrapper exits before `exec lym` unless `$1` is `lymfarm`. Only a direct `lym farm keys &lt;other&gt;` reaches it. LOW finding below.
- Card 3, root refusal: reachable only by a run outside sshd or a broken drop-in. The card states that; no finding.
- Card 3, missing policy prints nothing: reachable. On the setup script's first run the directory exists but no policy does, so the keys check passes.
- Card 4, setup script's keys-check refusal: reachable when the policy holds a peer with no key, for example after a failed `SyncPolicy`.
- Card 4, the "lym missing" and "farm user missing" refusals: reachable.
- Card 4, `WriteRootSteps` "writes nothing without `Dirs.Lym` or a valid port": not reachable from its one caller, `Start`. Finding below.
- Card 4, Windows script writes its setup record only when no step failed: reachable.
- Card 6, `holdForward` ends on a policy change: reachable. A removed policy file also ends it, because `ReadPolicy` returns the zero policy with nil error for a missing file (`policy.go:57-60`).
- Card 6, an unreadable or malformed policy holds the forward: reachable.
- Card 7, `ErrRunning` from the held lock: reachable. Under the peer-service unit, though, this exit is restarted in a loop. Finding below.
- Card 8, `KeepLinger` refused: reachable under a stricter polkit.
- Card 8, `ErrNoUserBus`: reachable through `wsl.exe -u` with no user manager running.
- Card 8, `Booted` false: reachable on a WSL distribution without systemd.
- Card 9, `--ssh-port` range refusal: reachable.
- Card 9, the exception (WSL, no farm user, no mode): reachable.
- Card 9, lacking-step rules, including dpkg: reachable.
- Card 10, tent refusal: reachable through `d.inTent`.
- Card 10, WSL with no `WSL_DISTRO_NAME`: reachable in an sshd login, where `WSLInterop` exists and the name is unset.
- Card 10, unit active: reachable.
- Card 10, own-user server outside the unit: reachable.
- Card 10, failing `ProbeOwnUser`: reachable.
- Card 10, NoBus or no-systemd direct start: reachable.
- Card 10, `ServingOff` starts no server: reachable.
- Card 11, serving machine with no recorded port refused: reachable.
- Card 11, `--ssh` port other than the recorded one refused: reachable only after a `lym peer start`. On every path before it, the guarded state recurs unguarded. Finding below.
- Card 12, own-user unit loaded → start through the unit: reachable. The outside-unit server case that card 10 guards recurs here unguarded. Finding below.
- Card 12, unit not loaded or `State` fails → direct spawn: reachable.
- Card 12, `PeerService` set or unset: reachable.
- Cards 13 and 14, wording-only lines: reachable as today.

**Findings**

1. **MEDIUM — design — card 12 (`plan:internal/machinecli#startOwnUserServer`), shared with card 8 (`OwnUserServerUnit`)**
   - Summary: card 12 starts a loaded own-user unit after the probe, without the `OwnUserServes` check that card 10 makes.
   - Effect: when a server started outside the unit still runs, `systemctl --user start` launches the unit's process. That process finds the lock held and exits `RunningExit`, which `RestartPreventExitStatus` keeps down. The unit is left failed, and `lym machine start` reports "started".
   - D10 says the unit takes over at the next `lym machine start` only "once that server has ended".
   - Evidence: `_lym/plan/12-machine-start-units.md:841-843` against `10-peer-start-verb.md:736`; `internal/machinecli/farmserver.go:128` (the `RunningExit` meaning).
   - Fix: card 12 checks `farmserve.OwnUserServes` before a unit start, and reports the server as running outside the unit, as card 10 does.

2. **MEDIUM — design — card 8 (`plan:lymnet/farmserve#PeerServiceUnit`) with cards 7, 10 and 12**
   - Summary: card 7's `ErrRunning` → `RunningExit` guard is reached under the peer-service unit, whose `Restart=always` has no `RestartPreventExitStatus`.
   - How it arises: a peer service started directly, through card 10's NoBus fallback or card 12's seam, still runs. A later `lym peer start` or `lym machine start` then starts the unit, because card 10 starts any unit that is not active and card 12 starts any loaded one. The unit's process exits 3, and systemd restarts it until the start limit fails the unit.
   - No card has a "peer service runs outside the unit" branch, unlike the own-user server.
   - Evidence: `08-farm-process-units.md:574-575`, `07-peer-service-mode.md:505`, `10-peer-start-verb.md:734-737`, `12-machine-start-units.md:844`.
   - Fix: give `PeerServiceUnit` `RestartPreventExitStatus=&lt;RunningExit&gt;`, and have cards 10 and 12 detect a service running outside the unit (for example, the lock held) before starting the unit.

3. **MEDIUM — consistency — card 11 (`plan:internal/peercli#offerDestination` / `runOffer`), with card 9 (`Record.SetupPort`, `storeSetupDestination`)**
   - Summary: card 11's "farm-user `--ssh` with another port is refused" guard compares against `Record.SSHPort`, which nothing sets until a `lym peer start`.
   - Card 11 says the `--ssh` port becomes the recorded one "as `storeSetupDestination` does today". But `storeSetupDestination` writes only `Record.SSH` (`lymnet/peerengine/setup.go:68-79`). Card 9 changes it only to validate through `sshdest`, and card 11 targets no peerengine symbol.
   - Effect: on an upgraded machine whose old drop-in holds the port in `Record.SSH`, an `--ssh` offer with another port passes unguarded and moves `Record.SSH` away from sshd's port.
   - The same change makes `runOffer`'s "the sshd port moved" note (`internal/peercli/verbs.go:153-156`) unreachable. Once card 9 points `SetupPort` at `SSHPort`, which offers never change, both reads always match.
   - Fix: card 9 (or card 11, adding the target) makes `storeSetupDestination` record `SSHPort` when none is recorded. Card 11 compares against `SSHPort`, else the port in `Record.SSH`, and drops or reworks the dead note.

4. **LOW — design — card 4 (`plan:lymnet/peerengine#WriteRootSteps`)**
   - Summary: the "writes nothing without `Dirs.Lym` or a port from 1 to 65535" branch cannot be reached from `WriteRootSteps`' one caller.
   - `peercli`'s `productionDirs` always sets `Dirs.Lym` or fails (`internal/peercli/cli.go:84-86`), and card 9's `Start` refuses a bad port first and always records one (`09-start-engine.md:648`).
   - As a quiet no-op it would also let `LackingRootSteps` name `sudo sh &lt;path&gt;` for a script that was never written.
   - Fix: drop the branch, or make it a fail-loud wiring error.

5. **LOW — design — card 3 (`plan:lymnet/farmserve#runKeysMode`)**
   - Summary: the keys mode's "user is not lymfarm → no output" branch is unreachable from its production entry.
   - sshd runs the command only inside `Match User lymfarm`, and card 4's wrapper exits before `exec` unless `$1` is `lymfarm`. Only a direct invocation reaches the branch.
   - Card 3 presents it as the farm user's `lym` deciding keys "for that account alone", but the account bound is held by the two layers above it.
   - Evidence: `04-root-step-scripts.md:353,356`; `03-keys-farm-mode.md:254`.
   - Fix: keep it as a stated third layer in card 3's Bound, or drop it. Card 4's sshd test row (`nobody`) cannot exercise it.

Tool calls:
1. grep of `peercli/cli.go` and `netstate` for who sets `Dirs.Lym`, and of farmserve/farmwire for `probeNotRoot` and `RunningExit`: the manifest did not cover `productionDirs` or the exit-code value.
2. Read of `peercli` `productionDirs`: to confirm `Dirs.Lym` is always set in production.

No throwaway repositories created.
