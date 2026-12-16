```yaml
lens: code-correctness
outcome: reported
```

**Task:** code-correctness lens only, checking each added or changed function and branch against a concrete input.

## Cases run

| Function or branch | Case run | Result |
|---|---|---|
| `farmcore.ParseDestination` | empty, `ssh://`, no user, default port, non-numeric port | correct |
| `farmcore.ParseDestination` / `peercli.runOffer` | `lymfarm@host:2222` without `ssh://` | F9 |
| `farmcore.ChoosePeer` | no entries, 0/1/2 matches, listed or unlisted, wrong user | correct |
| `farmcore.ChoosePeer` | `gate.farm.peers` holds only this machine | F11 |
| `farmcore.Admit`, `RunBar` | each branch | correct |
| `resolvePeer`, `choosePeerFarm` | unreadable record | correct |
| `resolvePeer`, `choosePeerFarm` | `machinename.Name` fails | F13 |
| `peerCause` | `PeerUnreachable` | F7 |
| `farmBar`, `listenerLeaser.Farm` | chosen peer B while farm A is connected | F1 |
| `listenerLeaser.Farm` | refusal in the report | correct |
| `runFarmPair` | hub barred as unlisted, machine already paired | F3 |
| `runFarmPair` | `--ssh` naming a machine other than the chosen peer | F6 |
| `runFarmStart`, `startFarmOverSSH` | barred choice, no origin, double choice | correct |
| `startFarmInBackground`, `joinFarmInBackground`, `run.go` | barred, unchosen, farm off | correct apart from F3 |
| `farmStartScriptPath`, render programs | two peers with one hub name | correct |
| `scheduler.request`, `nextLocked`, `grantHeads`, `measure` | peer at cap, all over cap, drain, unfit head | correct, no spin |
| `scheduler.report` | other peers hold every slot | F5 |
| `answerLease` | revoke or serve off while queued | correct |
| `answerLease` | cap lowered while queued | F4 |
| `queueReport` | refused peer | F10 |
| `admit` | missing policy, slots 0 | correct |
| `admit` | malformed policy file | F12 |
| `loadPairings`, `storePairing`, `checkServable` | earlier-build file, `..`, empty peer or origin | correct |
| `treeStoreItems`, `buildStoreItems` | store left in the earlier `<hub>` layout | F2 |
| `farmlisten` `control` / `drop` / `DownReason` | first, repeated and cleared refusal | correct |
| `writePolicy`, `SetServing`, `Revoke` | farm-user machine in own-user mode | F8 |
| `Approve` | policy written, then record write fails | F14 |
| `Approve`, `Revoke`, then `list` | revoke, then re-approve | F15 |
| `pinHubs`, `lowestFreePort`, `ensurePeerKey`, `MakeOffer`, `ReadOffer`, `ReadPolicy` | empty, exhausted and bad input | correct |
| `decodeConfig` peers | empty, duplicate, space | correct |

## Findings

**F1. BLOCKING, design. `internal/gatecli/farmroute.go` `listenerLeaser.Farm` (about lines 95-103)**
A connected farm that is not the chosen peer still receives the hub's runs.
- Scenario: the hub is paired with A, using the direct transport. The operator revokes A or drops it from `gate.farm.peers`, and B is chosen.
- `farmBar` passes because a peer is chosen.
- `Farm()` never compares `farm.Machine` with that peer.
- `ListenerDrain` (`farmcore/listener.go:258-275`) sees no change, because `farmForwardDestination` is empty for direct transport (`farm.go:562-566`) and the token is the same.
- `startFarmOverSSH` returns "already connected" (`farmssh.go:449-450`), so B is never started.
- A's policy still admits this machine, so A gets the tree. This breaks D1's revoke and D3's "outside the hub's peers never receives the hub's code".

**F2. BLOCKING, design. `internal/farmserve/treestore.go` `treeStoreItems`**
A tree store left in the earlier `trees/<hub>/` layout stops every trim.
- The new walk treats `<hub>` as a peer and its contents as hubs, including the held-tree list file (`treestore.go`, `filepath.Join(s.dir, lymdirs.FarmTreeListName)`) and checked-out files.
- For a regular file `p`, `os.Stat(p/<list>)` returns ENOTDIR. That is not `fs.ErrNotExist`, so the function returns the error.
- `cacheItems` then fails. `trim` logs "nothing is trimmed" (`trim.go:116-120`), and `pressure` runs no trim, until the tmpfs is remounted.
- The card says the old entries age out through the trim; they cannot.
- `buildStoreItems` does not error on the old layout, but lists pieces of an old build as separate items.

**F3. BLOCKING, design. `internal/gatecli/pair.go:209-215`**
A barred hub can be given an unlisted machine as `gate.farm.ssh`, which then counts as its first peer.
- Scenario: `gate.farm.peers=[osl46]` with osl46 not yet approved; the record approves septim for another hub; septim is the one paired farm machine.
- The choice is `PeerUnlisted`, so `pairedFarmDestination` returns septim, and line 251 writes it to `gate.farm.ssh`. `joinFarmInBackground` can run this with no operator step.
- The next call matches septim uniquely and chooses it ahead of the listed peers, so the hub's code goes to a machine nobody listed.
- Card 9 allows the paired destination only for a hub with no approved peer.

**F8. BLOCKING, design. `internal/peerengine/policy.go` `writePolicy`**
On a farm-user machine that has run `serve on --own-user`, revoke and serve off never reach the farm policy file.
- `record.Mode == ModeOwnUser` returns `PolicyInRecord` even when `farmUser` is true, and nothing ever resets `Mode`.
- `/var/lib/lymfarm-policy/policy.json` keeps its old approvals with `serving_off` false.
- The farm-user server therefore keeps granting leases to a revoked peer and after `serve off`, and the CLI says nothing.

**F4. MEDIUM, design. `internal/farmserve/connection.go:533-538` `answerLease`**
Re-admission discards the new share.
- A request queued under cap 4 and granted after the operator lowers the cap to 1 still gets up to 4 slots, because `withinCapLocked` uses the queued snapshot.
- D4 rereads the policy at every lease and holds the peer to its cap.

**F5. MEDIUM, design. `internal/farmserve/scheduler.go` `report`**
A fully busy farm looks free to a peer.
- When other peers hold every slot, the report has `Slots: 0` with their holders filtered out.
- `newSlotQueue` uses `max(slots, 1)` (`gateslot/chooser.go:442-443`), so `farmWait` returns 0.
- The chooser sends the run to the farm, where it queues behind runs it cannot see instead of running locally.

**F6. MEDIUM, design. `internal/gatecli/pair.go:216-254`**
`--ssh` is replaced by the chosen peer's destination.
- With `gate.farm.peers=[B]` and `pair --ssh A`, `choosePeerFarm` overwrites `cfg.Farm.SSH` with B.
- The user check, setup script, probe and start all target B.
- `writeMachineKey` then writes A to `gate.farm.ssh` without A ever passing the root-login check.

**F7. MEDIUM, design. `internal/gatecli/farmpeer.go` `peerCause`, `PeerUnreachable`**
The way forward does not work as written.
- `lym peer offer --ssh …` omits the required `<machine>` argument (`cobra.ExactArgs(1)`).
- "Approves its token here again", without `--hubs` or `--slots`, also wipes the hubs and cap this machine accepts from that peer.

**F9. LOW, design. `internal/peercli/verbs.go` `runOffer`, `farmcore/peers.go`**
`--ssh lymfarm@host:2222` is accepted and parsed as port 2222. OpenSSH reads `host:2222` as a hostname, and it replaces a working `gate.farm.ssh` as the destination.

**F10. LOW, design. `internal/farmserve/peers.go` `queueReport`**
A refused peer has a zero share, so the report carries the uncapped farm slot count.

**F11. LOW, design. `internal/farmcore/peers.go` `ChoosePeer`**
With `gate.farm.peers` naming only this machine, the cause reads "names , which this machine approves no peer of" and its way forward approves nothing.

**F12. LOW, design. `internal/farmserve/peers.go` `admit`**
A malformed or unreadable policy file is reported to the peer as "does not approve peer", with a re-approval as the way forward. The real cause is only logged.

**F13. LOW, design. `internal/gatecli/farmpeer.go`**
A `machinename.Name` failure is printed as "the peer record cannot be read".

**F14. LOW, design. `internal/peerengine/record.go` `Approve`**
The policy is written inside the mutate function, before the record. If the record write fails, the policy grants a peer the record does not hold.

**F15. LOW, design. `internal/peerengine/record.go` `Approve`, `internal/peercli/list.go`**
Re-approving a revoked peer keeps its `Revoked` entry, so `list` shows it both as approved and as revoked.

**F16. LOW, design. `internal/farmserve/pairings.go` `loadPairings`**
A peer named like `x.json` (the name rule allows dots) makes its directory match the earlier-build glob, giving a failed remove and a wrong warning at every start.

**F17. LOW, design. `internal/peercli/verbs.go` `destinationParts`**
`ssh://root@[::1]` with no port gives the suggestion `[[::1]]:22`.

## Tool calls
1. Read the rest of `answerLease`, plus `scheduler.weigh` and `scheduler.cancel`: the manifest showed `answerLease` only up to the dependency step, and did not show `weigh` or `cancel`.
