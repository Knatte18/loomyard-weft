```yaml
lens: code-affected-set
outcome: reported
```

I'm reviewing the diff through the code-affected-set lens: what the changes force outside their own lines.

**Affected set per change**

| Change | Set found | Covered? |
| --- | --- | --- |
| `gate.farm.storage` key | config, keynames, template, doc, test, `docs/gate-farm.md`, overview | Yes |
| `LeaseRequest.Storage` and `LeaseAnswer.Storage` | Both `farmchoice.go` requests, the grant path in `connection.go`, the pairing test, `farmStorageNote` | Yes. Test requests in `farmlive`, `hubview` and `farmattempt` name no storage, get RAM, and assert no root. |
| `QueueReport` bounds and disk root | `farmStatusOf`, `status.go` help, `docs/gate-farm.md`, the farm status test | Yes |
| Run files moved to the disk root | `gatecli` farm rig, dotnet, python, peerlink and own-user tests; `farmlive` tests that call the runner directly; the log path test | Tests yes. Comments that still say RAM root: no (F1, F4). |
| Trims and clean-ups run beside runs | Every `usageMarker` kind; `buildstore.go`, `rust.go`, `golang.go`, `dotnet.go` updated | `python.go` and `node.go` not (F2) |
| A grant marks a tree store used | `joinLease`, `markPath`, `doc.go`, `trim.go` | `treeStoreItems` doc not (F3) |
| Own-user identity directory split from the caches | `ownStores`, `peers()`, `prune.go`, `netdirs`, `lymdirs`, docs, test | `identityOfPeer` doc and error text not (F5) |
| `DiskRootSettings` in record and policy | `policyOf`, `SetDiskRoot`, peerengine and peercli docs, tests | `Leave`'s doc not (F6) |
| `lym peer disk-root` verb | cli, `doc.go`, overview, `docs/gate-farm.md` | Yes. The neighbouring `ram-root` help not (F7). |
| `ramRoot` renamed to `storageRoot` | All Go users | Yes |
| Disk files outlive the server | The path that stops the server once the farm role goes | Not covered (F8) |
| `PATTERN-gate-farm` | `PATTERN.md` and its background | Both updated. My directive declares no PATTERN change, so nothing is missing. |
| Stencils and specs | The grep for farm with RAM or disk hit none | Nothing to change |
| Commit messages | Five commits, no trailers, no measured or improvement claim | No finding |

**Findings**

- **F1. LOW, consistency, `lymnet/netdirs/farmnames.go:100`**
  - Summary: Constant docs still place run directories, tree stores and kept builds in the RAM root alone.
  - Evidence: `farmnames.go:100`, `103`, `106`, `109`, `157`, `161` and the mirrors at `internal/lymdirs/dirs.go:565`, `568`, `571`, `574`, `628`, `632` say "in the farm's RAM root". With the default storage these lie in the disk root. The diff corrected `FarmPeersDirName` in the same files. `FarmRAMRootDir` (`farmnames.go:42`, `dirs.go:560`) also says it "holds the files of a run on the farm".
  - Fix: Say "in either of the farm's roots" in each, and limit `FarmRAMRootDir` to the runs of hubs on `ram`, plus where every run sees its files.

- **F2. LOW, consistency, `lymnet/farmserve/python.go` (`uvLockDependencies.markUsed`) and `lymnet/farmserve/node.go:92`**
  - Summary: Two `markUsed` docs rest on "no trim runs meanwhile" while a run holds slots, which the diff made false.
  - Evidence: `diskRoot.trimLive` and `diskRoot.clean` now remove any kind of item beside runs. What protects the mark is `storageRoot.uses`, taken in `useDependencies`. The diff removed the same sentence from `rust.go`.
  - Fix: Drop the sentence from both docs.

- **F3. NIT, consistency, `lymnet/farmserve/treestore.go:188`**
  - Summary: The `treeStoreItems` doc says a store's last use is "when it last listed a tree as held".
  - Evidence: `joinLease` (`treestore.go:63`) now marks the list at each grant.
  - Fix: Say the last use is the hub's latest grant or the latest tree listed.

- **F4. NIT, consistency, `lymnet/farmserve/launch.go:42`**
  - Summary: `MountSteps.View` is documented as "what the runner sees of the RAM root", but its binds now come from either root.
  - Evidence: `peerroot.go` `runView` binds from `d.path` and `d.peer.stores`, which may lie on disk. `treestore.go:172` ("a full RAM root never leaves it torn") has the same staleness.
  - Fix: Say "of the farm's roots" and "a full root".

- **F5. LOW, consistency, `lymnet/farmserve/identity.go` (`identityOfPeer`)**
  - Summary: Its doc and an operator-facing error still say the directory holds the peer's caches.
  - Evidence: The doc reads "the peer whose caches lie at dir" and "keeps its id for as long as its caches stand". The refusal says "remove that directory as root, which holds caches alone". Both callers now pass the empty identity directory (`storageroot.go` `identity` and `peers`), and the caches lie elsewhere.
  - Fix: Describe the directory as the record of the peer's id, and have the refusal say it holds no file of its own.

- **F6. NIT, consistency, `lymnet/peerengine/block.go:42`**
  - Summary: `Leave`'s list of what stays names the RAM root size but not the new disk root settings, which stay too.
  - Evidence: `Leave` clears only `Joined`, `Send`, `FarmAll`, `Relay` and `Peers`, so `Record.DiskRoot` survives.
  - Fix: Add the disk root settings to the sentence.

- **F7. LOW, consistency, `internal/peercli/cli.go:267`**
  - Summary: The `ram-root` help says the farm "keeps its runs' files in" the RAM root, with no word that only hubs on `ram` use it by default now.
  - Evidence: `cli.go:267` and `cli.go:269-270`, against the `disk-root` help beside it.
  - Fix: Say it is the root for hubs whose `gate.farm.storage` is `ram`, and for every hub while the machine allows no disk.

- **F8. MEDIUM, design, `lymnet/farmserve/rootkeeping.go` (`keepRoots`)**
  - Summary: Once the machine loses its farm role, nothing cleans the disk root, so a hub's files stay on disk without limit.
  - Evidence: `docs/overview.md` says the peer service starts the server "while the machine has a farm role, and stops it once the role goes". All disk clean-up runs inside the server: `keepRoots`, and the prune in `serveHeld`. `lym peer disk-root empty` only records an order for a running or next server (`internal/peercli/diskroot.go`, `diskRootEmptyNote`). So after `lym peer leave`, or after the last peer is dropped, the files stay. The goal says "nothing stays on disk longer than one day after its last use". The RAM root had no such leftover, since a restart cleared it.
  - Not verified: I read the stop in the overview only, not in the peer service's code, so I don't know whether the stop path could empty the root first.
  - Fix: Have the server empty the disk root when it ends because the policy covers no peer. Otherwise state in `docs/gate-farm.md` that the files stay, with the step that removes them.

**Tool calls**

1. Grep for `ram-root`, `RAMRoot` and farm with RAM or disk across docs, contracts and Go. My context held file names only for most hits.
2. `farmnames.go`, `docs/security.md` and `docs/gate-farm.md` RAM mentions. The diff showed only the changed lines.
3. Grep for "RAM root", "no trim runs" and users of `FarmConfig` and `LeaseRequest`. My context lacked the callers outside the diff.
4. The `ram-root` help, `block.go`, `launch.go`, the `farmlisten` lease sites and the overview's farm section. None were in context.
5. The rest of `docs/gate-farm.md` on RAM size, swap and refusals, plus commit trailers. I had only the diff hunks.
6. `farmlive` and `gatecli` integration tests that read farm paths. I needed to see whether they assert the old root.

I created no throwaway repository.
