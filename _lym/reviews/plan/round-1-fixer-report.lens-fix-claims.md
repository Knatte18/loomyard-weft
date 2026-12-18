```yaml
lens: fix-claims
outcome: reported
```

Task: check the claims the fix added or rewrote in the plan cards against the code at HEAD.

**1. MEDIUM — card 2, `runOffer` fills `OfferRequest.Hubs` from `d.liveHubs` with packages**
- The claim is that each live hub with the farm on whose `gate.farm.peers` names the peer is read from `d.liveHubs`, "with its `gate.farm.packages`".
- `linkedHub` (`internal/peercli/link.go:26-43`) has `Shortname`, `Prime`, `Enabled`, `Peers`, `Scoper`, `SSH`, `Listen` and `FarmLanguage`.
- It has no `Packages` field and no origin.
- `OfferHub` needs both. Card 2 does not list `linkedHub` or `liveHubs` in its Edit list, and `liveHubs` is under Uses only.
- As written, the step cannot be carried out from `liveHubs` alone.
- The card should either add `Packages` and an origin to `linkedHub` and `liveHubs` and list them under Edit, or take hub origin and packages from the same source as card 7's `hubFactsReader`.

**2. MEDIUM — card 10, test flags set "an empty `PolicyFile` on the service's `Dirs`"**
- The claim implies an empty `PolicyFile` is harmless.
- `Dirs.appliedPath` is `filepath.Join(filepath.Dir(d.PolicyFile), netdirs.PeerSetupAppliedName)` (`lymnet/peerengine/dirs.go:70-72`).
- With an empty `PolicyFile` this resolves to a relative `./<applied name>`, in the process's working directory.
- The sync's policy write (`lymnet/peerengine/policy.go:117,131`) uses `filepath.Dir(dirs.PolicyFile)` and `records.WriteFile(dirs.PolicyFile, …)` in the same way.
- An empty path is a no-op only in `farmserve` (`serve.go:120-122`: "an empty path reads as no file"), not in `peerengine`.
- The claim that the flags "skip … the policy write" holds only if the sync is guarded on farm-user mode. The card does not say so.
- It should name that guard, or point `PolicyFile` at a path under the test's temp state directory instead of leaving it empty.

**3. LOW — card 4, "its lock file (`KeyPath(peer)` plus the lock suffix `ensurePeerKey` uses, taken first)"**
- This holds. `ensurePeerKey` locks `filepath.Join(credential, fileName) + keyLockSuffix` (`offer.go:169-173`), and `KeyPath` is the same join (`dirs.go:54-56`).
- `keyLockSuffix` is unexported but in package `peerengine`, which is where `dropMarkedPastCap` lives, so it is visible.
- The new test claim "no file named for that peer left in the credential directory" depends on this lock file. It also depends on the public key file, which `dropMarkedPastCap` already removes.

**4. LOW — card 5, `Approve` "removes [a hub's origin] from `Declined`" and a `DeclinedHub` type**
- `AcceptedHub` has only `Origin` and `Port` today (`record.go:30-35`), so `Packages` and `Peer.Declined` are new in this plan. The edits are internally consistent.
- Card 5's Edit list names `lymnet/peerengine#Peer`. Card 5 does not say the policy carries `Declined`, which is harmless.

**Claims that hold**
- `deps.liveHubs` exists (`cli.go:68-69`) and `productionDeps` wires it (`cli.go:109`).
- `SyncLinkLine`, `linkLineRefusal` and `farmUserNote` exist in `verbs.go` as card 11 states.
- `Revoke` exists (`record.go:322`).

**Tool calls**
1. A `grep` and `sed` over `link.go`, `offer.go`, `dirs.go` and `record.go` read the `linkedHub` fields, the key lock path, `PolicyFile`, `AcceptedHub` and `Revoke`. My context lacked the code behind these claims.
2. A second `sed` and `grep` read the rest of `linkedHub`, `appliedPath`, the other `PolicyFile` uses and `KeyPath`. The first call cut off partway and did not show them.

No throwaway repository created.
