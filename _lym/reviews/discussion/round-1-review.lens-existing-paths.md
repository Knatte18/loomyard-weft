```yaml
lens: existing-paths
outcome: reported
```

Lens existing-paths: tracing the existing code paths that write, reset or read each state the record introduces or changes.

**Paths traced, per decision**

- D1, `internal/machinecli/release.go` `releaseTentRefusal` (`d.inTent()`), the refusal the peer verbs copy: survives.
- D1/D2, `internal/lymrelease/doc.go` trust rules (a pin, or the machine's own key when it holds a key and no pin), which `approve` compares: survives.
- D3, `writeFarmMachineSetup` (`internal/gatecli/farmmachine.go:106-137`) drops the hub from the other farm machines. The record removes that rule: survives.
- D3, `pairedFarmDestination` (`farmmachine.go:143-183`) and its callers `pair.go:207` and `farmssh.go:722`: **breaks**, F1.
- D3/D4, Septim's farm server and setup script of today, which read a policy file whose directory only a rerun of the setup script makes: **breaks**, F2.
- D5/D4/D7, the listener state record `farmlisten.State` (`state.go:48-82`) and its readers (`hubview/farm.go`, `hubview/gateruns.go`, the gateslot chooser): **breaks**, F3.
- D6/D9, own-user install "under one machine-wide lock it shares with the listener's install" (`farmlisten/release.go`, `lymrelease/install.go`): **breaks**, F4.
- D6/D9, the listener's Update path for a farm of another build (`farmlisten/doc.go` # Update) and `farmserve/update.go`'s self-update into `lymdirs.FarmInstallDir`, met by an own-user server that "swaps no binary": **breaks**, F5.
- D6, `runnerAttributes(nested)` and `startInNamespaces` (`launch_linux.go:17-28`, `launch.go:131-137`), the existing unprivileged user-namespace start of each runner: survives. The runner already makes its mounts in a user namespace of its own.
- D6, the runner masks of the install dir and the RAM root's stores (`serve.go:76`, `serve.go:145`): survives.
- D7, `RunBar` (`farmcore/placement.go:96-130`) `KeptOffFarm && !FarmAsked`, `BarFarmOff`, `BarHostLocal`: survives. D7's "barred tier runs here" and "`local` wins" both follow from how RunBar already orders its bars.
- D8, `hubview/gateruns.go` and `hubview/farm.go`, which read the listener state: covered under F3.

**Findings**

F1 — MEDIUM, design, `decision-record.md` D3 (line 68)
- Summary: D3 drops the one-farm rule, but `pairedFarmDestination` fails once several farm-machine records name a live hub. The record does not mention it.
- Evidence: `internal/gatecli/farmmachine.go:143-183`.
  The function returns "%d farm machines are paired with this machine … way forward: run `lym gate farm pair --ssh <destination>` … naming one of them".
  `pair.go:207` and `farmssh.go:722` both call it.
- Effect: once a hub keeps pairings with Septim and a second farm-user peer, `lym gate farm pair` without `--ssh`, and the check at `farmssh.go:722`, refuse or misread.
  The way forward they print points back to the single-farm model D3 removes.
- Fix: D3 states how a destination is resolved per peer once several records stand.

F2 — MEDIUM, design, `decision-record.md` D3 (line 67) and D4 (lines 83-84)
- Summary: on Septim today no policy directory exists, because "a directory the setup script makes once" needs a rerun of the setup script. Until then `revoke`, `serve off` and the caps cannot reach Septim's server, and the record bounds only the `authorized_keys` gap.
- Evidence:
  - D4 line 84 puts the policy file in a directory the setup script makes.
  - D3 line 67 says the carry-over acceptance holds "until the operator approves that peer anew".
  - D1 line 35 says only that the login stays until the setup script reruns.
  - Today's script comes from `writeFarmMachineSetup` (`internal/gatecli/farmmachine.go:111`).
- Effect: during the carry-over, an updated farm-user server on Septim finds no policy file. The `lym peer` verbs have nowhere to write one, so `serve off` and `revoke` on Septim take no effect, against D4's "rereads at every lease" bound.
- Fix: state what the server does with no policy file, and what `serve off` and `revoke` do on a machine whose setup script predates the directory.

F3 — MEDIUM, design, `decision-record.md` D4 (line 80), D5 (line 101) and D7 (line 128)
- Summary: the listener state record holds one queue, one forward, one refused farm and one lost farm. D4 and D5 make it mirror one queue and one forward per peer, while the chooser and the hub view read that single-farm shape. The record is silent on the record shape.
- Evidence: `internal/farmlisten/state.go:59-82` has `Farms []Farm`, but `Queue *farmwire.QueueReport`, `Refused *RefusedFarm`, `Lost *LostFarm` and `Forward *ForwardState` are single.
  Readers: `internal/hubview/farm.go`, `internal/hubview/gateruns.go`, and `internal/gateslot/chooser.go` (named in the plan notes).
- Effect: per-peer caps (D4), per-peer forwards (D5) and the per-peer finish estimates of `auto` (D7) have no field to land in. The chooser and the farm panel read one peer's queue as the whole.
- Fix: D5/D7 state that the state record keeps queue, forward and down cause per peer, and that its readers read them per peer.

F4 — LOW, design, `decision-record.md` D6 (line 118)
- Summary: D6 has the own-user server install "under one machine-wide lock it shares with the listener's install", but no such lock exists today. The listener's install holds only an in-process mutex.
- Evidence: `internal/farmlisten/release.go:84-221` locks only `h.mu`, and `internal/lymrelease/install.go` holds no lock.
  Every hub on the machine runs a listener of its own.
- Effect: the sentence reads as reuse of an existing guard, so a plan may assume one. The lock is new state, needs a `lymdirs` name under `PATTERN-lym-files`, and must also serialize the listeners of several hubs.
- Fix: mark the lock as new and name what it serializes.

F5 — LOW, design, `decision-record.md` D6 (line 118) and D9 (line 157)
- Summary: the listener's existing Update path still sends a farm of another build that takes no releases a bare binary to put in place. An own-user server "swaps no binary of its own", and the record does not say how it answers such a frame.
- Evidence:
  - `internal/farmlisten/doc.go`, # Update: a farm "of another build, is sent the lym of the verified release this machine holds … takes the binary once its active runs end, restarts as it".
  - `internal/farmserve/update.go:1-3`: the server "puts it in place and restarts as it", into the install dir `lymdirs.FarmInstallDir` = `/var/lib/lymfarm` (`internal/lymdirs/dirs.go:503`), which an own-user machine lacks.
  - `lymrelease/doc.go`: a hand-deployed or dev `lym` holds no verified release, which is likely on OSL46.
- Fix: D6 or D9 states that an own-user server refuses the Update frame, and with what down cause.

Tool calls:
1. grep of `lymdirs` farm names and `farmserve/serve.go` RAM-root options: to find the install-dir and RAM-root paths an own-user server meets, which the manifest lacked.
2. `pairedFarmDestination` body and callers: the reader of the multi-farm state D3 creates, not in context.
3. grep for locks in `farmlisten/release.go` and `lymrelease/install.go`, the head of `farmserve/update.go`, and `machinecli` start: to check D6's shared-lock claim and the self-update path.
4. `farmlisten/state.go` fields and the readers of `State`: the listener record D4, D5 and D7 change.

No throwaway repository created.
