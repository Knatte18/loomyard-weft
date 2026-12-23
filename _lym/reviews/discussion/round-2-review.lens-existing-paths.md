```yaml
lens: existing-paths
outcome: reported
```

Task: existing-paths lens, tracing the running code that writes, resets or reads each state the record's decisions introduce or change.

**Paths traced**

- D1/D2, `startOwnUserServer` and `startPeerService` in `internal/machinecli/farmserver.go` (go by accepted hubs and by `PeerService`): survives, the record replaces both rules by the role.
- D1, step 10 of the Windows script, which runs `lym peer start`: survives, D14 says it starts nothing before a join.
- D1/D4, `peerengine.Start`'s WSL exception on a send-only machine: breaks (E3).
- D3, rename against this machine's own key file, which is named after the peer: breaks (E1).
- D3/D4, `DiscoveryKey`'s cap: survives, unproved keys alone are evicted.
- D3/D4, `closeLinksNotAdmitted` each minute, and the WSL branch of `refresh`: survives only as replaced code. The record's admission is by key proof there.
- D5/D8, `SyncLinkLine` (a line only for a peer in own-user mode): survives, the record redefines who has a line.
- D6, `loadPairings`, `pruneRevokedPeers` and the start probes: survives, the probes run before either touches a pairing.
- D7, `Policy.Pool` in today's farm server, reading the machine's own entry: misreads it (E6).
- D7, `Install` and the deploy as writers of the installed `lym` and the release directory: breaks the kept copy (E2).
- D7, `sharedOffer` after a swap back: survives, the share is withdrawn.
- D7, the peer setup script, which installs the operator's `lym`: breaks the swap back (E4).
- D7, `restorePrevious` and the farm's own update record: survives, a login-started server is not a swapped start and records nothing.
- D7/D15, the peer service's `syscall.Exec` after an install: survives.
- D9, `RAMRootSlots`, `SizeRAMRoot` and `LackingRootSteps`: survives, all read the pool through one function.
- D10, `DeliverMachine`: survives, the record states the first-copy effect.
- D12, `warnUnknownKeys`, the hub walk and the machine file: survives. The walk keeps an unknown key, and a key retired as a machine key passes the load, as `gate.farm.slots` does.
- D13, `UserUnits.Keep`, the only writer of the unit file: gap between the upgrade and the join (E7).
- D15, every reader of the peer record as the possible first reader: breaks the derived send half (E5).
- D15, `tools/deploy` `run`'s early returns: partly breaks (E8).

**Findings**

**E1. MEDIUM, design, `_lym/discussion/decision-record.md:102`**
- Summary: D3's rename moves the entry, the flag bindings and the SSH key line, but not this machine's own key for that peer, which is filed under the old name. After the rename this machine makes and proves a new key. The renamed machine still records the old one, and D3 never takes a new key by itself, so the link stays refused.
- Evidence: `lymnet/peerengine/pending.go:154-170` (`DiscoveryKey` makes a key when `KeyPath(peer)` is missing). `lymnet/peerservice/exchange.go` calls it with the name in the hello. `lymnet/farmserve/modesownuser.go:168` and `internal/gatecli/farmssh.go:100` also find the key by name.
- Fix: state in D3 that this machine's own key for the peer moves to the new name with the entry, and that until then it proves the key of the entry the caller's proof matched.

**E2. MEDIUM, design, `_lym/discussion/decision-record.md:247`**
- Summary: D7 keeps "the release it replaces" with the installed `lym`, but that `lym` need not belong to the stored release. A production deploy whose release gate fails, or whose HEAD moved, leaves a new `lym` installed and writes no release. A hand install does the same. The next install or deploy would then keep a manifest with a foreign `lym`, over a good earlier copy. The farm user's login refuses that copy by its hash, so the swap back has nothing.
- Evidence: `tools/deploy/main.go:151-172` (returns after the install with "no release is written"). `lymnet/lymrelease/share.go` (`Share`: a dev build or a hand deploy ends the hold). `lymnet/peerengine/login.go` (`sha256sum` check against `lym_sha256`).
- Fix: keep the copy only when the installed `lym` hashes to the stored manifest, else leave the earlier copy. The deploy must take its copy before it installs the new `lym`.

**E3. MEDIUM, design, `_lym/discussion/decision-record.md:145`**
- Summary: for a send-only WSL machine D4 does not say what tells the second join that the script has run. Today the farm user's existence tells it, and the send-only script creates none. The setup record is written by a farm step that measures the RAM root. The existing exception would therefore hold again, and the join would write the script and stop every time.
- Evidence: `lymnet/peerengine/start.go`, `Start` (`result.Exception = request.WSL && !request.FarmUser && next.Mode == ""`). `lymnet/peerengine/windowssetup.go`, step 9 of `windowsSetupScript` (`df` of the RAM root).
- Fix: name the sign, for example a setup record the send-only script writes with its kind, or a fresh status feed. Say that `LackingRootSteps` compares against the script the role calls for.

**E4. MEDIUM, design, `_lym/discussion/decision-record.md:444`**
- Summary: D15 names the peer setup script as lacking "while the farm user's `lym` is another build and no release brings the operator's". That is also the state after D7's swap back, since the operator's `lym` is the failed release and the share is withdrawn. The script then installs the failed build over the restored one, past the recorded refusal.
- Evidence: `lymnet/peerengine/setup.go`, `renderSetupScript` (pipes `dirs.Lym` into `installServerScript`), which reads no refusal.
- Fix: except a build whose release D7 records as refused. Say in D7 what a run of the script for another reason, such as a package, does to a refused release.

**E5. MEDIUM, design, `_lym/discussion/decision-record.md:410`**
- Summary: D15 writes the derived role at the new build's "first read" of the record, and drops the send half for good when no hub had the farm on "at that read". Several readers cannot read hubs. The own-user farm server reads the record at its start and reaches no hub facts. A hub whose config fails to read is left out with only a log line. If such a reader comes first, a machine that sends today loses its send half until `lym peer join --send`.
- Evidence: `lymnet/farmserve/modesownuser.go` (`ownUserRAMRootSize`, `ownUserSenders`). `internal/peercli/link.go`, `liveHubs`.
- Fix: name the one writer, the peer service, which has `HubFacts`. Other readers use the derived role without storing it, and nothing is written while a live hub does not read.

**E6. LOW, design, `_lym/discussion/decision-record.md:225`**
- Summary: today's farm server counts the machine's own policy entry as a sender's. `Policy.Pool` adds at least one slot per entry, so the pool grows by one until the new build serves there. `lym peer list` and the RAM root are affected only if the entry is also in the record.
- Evidence: `lymnet/peerengine/policy.go`, `Policy.Pool` (`pool += max(peer.Slots, 1)`). `lymnet/farmserve/serve.go:375`.
- Fix: state the one extra slot as the cost, bounded by the upgrade.

**E7. LOW, design, `_lym/discussion/decision-record.md:364`**
- Summary: only `lym peer start` writes the unit file, so an own-user farm upgraded by a release keeps a unit without `MemorySwapMax=0`. If swap is turned on before the operator's join, D13's check of the memory controller passes, the server inside the old unit refuses, and the start reports success.
- Evidence: `internal/peercli/start.go`, `keepAndStart` (the caller of `Keep`). `lymnet/farmserve/unitstarts.go`, `OwnUserServer`.
- Fix: have the peer service bring the unit file up to date before it starts the server.

**E8. LOW, consistency, `_lym/discussion/decision-record.md:432`**
- Summary: D15 says the first deploy restarts a peer service that has recorded no build. The deploy returns before its last step on a machine without the release key, on a failed release gate and on a moved HEAD, each with the new `lym` installed. A restart placed beside `startListeners` misses all three.
- Evidence: `tools/deploy/main.go:145-172`.
- Fix: say that every production deploy that installed `lym` does the restart, whether or not it signs.

**Tool calls**

1. Grep for the retired key's readers and config pruning functions: my context held only their names.
2. Grep for instruction texts with the old verbs and for users of `KeyPath`, `KeyFile` and `Pool`: callers one hop beyond the manifest.
3. `tools/deploy/main.go` and `lymnet/peerengine/ramroot.go`: the deploy's return paths and the pool's readers were not in context.
4. `internal/yamlengine/reconcile.go`, `internal/yamlengine/layers.go` and `internal/configengine/config.go`: whether a reconcile removes D12's keys.
5. `pattern/PATTERN-config-layers.md` and `internal/gateslot/config.go`: how the machine layer takes a retired key.

I created no throwaway repository.
