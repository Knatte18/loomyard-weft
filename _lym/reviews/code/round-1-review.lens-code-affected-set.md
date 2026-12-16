```yaml
lens: code-affected-set
outcome: reported
```

**Task:** code-affected-set lens. I looked for what the diff's changes force outside the lines it touches.

## Set per change

| Change | What I found | Covered? |
|---|---|---|
| Start script and log moved to `<InstallDir>/<peer>/` | `farmssh.go`, install and start programs, `pair_integration_linux_test.go` | yes |
| | `docs/gate-farm.md:108` and `:517`, `lymdirs` comment at `FarmStartScriptPrefix` | **no** (F2) |
| Pairing file at `<peer>/<hub>.json`, dialer key | store, load, `join`, `farmserve` doc and tests | yes |
| Tree and build stores at `<peer>/<hub>` | trim walkers, `serve.go` masks, store tests, `TestSeesTheWorktree` | yes |
| | a tree store left by an earlier build, which `ramRoot.sweep` keeps and the trim reads | **no** (F1) |
| `QueueReport.Slots` and holders now per peer | listener, chooser, `farmwire` doc | chooser was told |
| | hub view farm panel and `gateruns.go` | **no** (F3) |
| `gate.farm.ssh` replaced by the chosen peer's destination | `gatecli` paths, `farmdoc.go`, `overview.md`, parts of `gate-farm.md` | yes |
| | `gate-farm.md` SSH transport and setup passages | **no** (F4) |
| New peer keys in the credential dir, new `peers` state dir | `grants.yaml`, `lymdirs/doc.go` | yes |
| | `CredentialDirName` comment, `PATTERN-lym-files` | **no** (F5) |
| Hand-written peer record and policy in tests | `PATTERN-test-stand-ins` | **no** (F6) |
| New per-connection policy recheck loop | `PATTERN-daemon-wakeups` | **no** (F7) |
| `gate.farm.peers` key | template, config spec, `configreg` test, `gateslot` doc, `overview.md` | yes |
| `lym peer` module | `main.go`, sandbox coverage, `PATTERN-cli-cobra`, package tree, shell guard, settings golden | yes |
| Protocol 15, `BarNoPeer` renumbering, `newFarmPairing` and `scheduler` signatures | tests and callers | yes |
| Declared PATTERN changes, commit trailers, stencils | none declared, none owed, none touched | n/a |

## Findings

**F1. BLOCKING, design.** `internal/farmserve/treestore.go` (`treeStoreItems`)
- **Summary:** a tree store an earlier build left at `trees/<hub>/` stops every trim.
- **Path:** `ramRoot.sweep` keeps `trees/` across starts (`ramroot.go:101`). The new walker reads `<hub>` as a peer and each entry inside the store as a hub, including plain files such as the held-tree list.
- **Failure:** `os.Stat(<file>/<list name>)` returns ENOTDIR. That is not `fs.ErrNotExist`, so `cacheItems` fails, and both `pressure` and `trim` only warn (`trim.go:103`, `:119`).
- **Effect:** nothing is trimmed until the RAM root is remounted. Card 7 says the old entries "age out through the trim".
- **Basis:** read from the code, not run.

**F2. MEDIUM, consistency.** `docs/gate-farm.md:108` and `:517`
- **Summary:** both still send the operator to `/var/lib/lymfarm/start-<hub>.log`. The log is now `/var/lib/lymfarm/<peer>/start-<hub>.log` (`farmpeer.go:104-105`).
- **Related:** the `FarmStartScriptPrefix` comment (`internal/lymdirs/dirs.go:616-617`) says the script lies under the install directory, without the peer directory.

**F3. MEDIUM, design.** `internal/hubview/farm.go:208-210`, `internal/hubview/gateruns.go:53-54`
- **Summary:** the farm panel now shows this peer's cap as the farm machine's slot count, and hides other peers' holders.
- **Evidence:** `queue.Slots` and the holders come from the listener's per-peer report (`scheduler.report(peer)`, `connection.queueReport`). The field comment still says "the farm's slot count". `docs/hub-view.md:189` promises every farm machine's "slots and holders".
- **Effect:** a farm that other peers have filled reads as idle, with 0 slots or only the peer's cap.

**F4. LOW, consistency.** `docs/gate-farm.md:245`, `:18-36`
- **Summary:** the SSH transport section still says the listener keeps a session to `gate.farm.ssh`. It now goes to the chosen peer's destination.
- **Setup walkthrough:** it does not say that `pair` starts no server until the peer approvals exist. Only the later Peers section covers approvals.
- **Basis:** card 9 asks for the passages that describe `gate.farm.ssh` alone to be replaced.

**F5. LOW, consistency.** `internal/lymdirs/dirs.go:26-28`, `pattern/PATTERN-lym-files.md` (Machine-wide state)
- **Summary:** both list what the credential directory holds without the per-peer SSH private keys.
- **Also:** the pattern's list of state subdirectories lacks the new `peers` directory.

**F6. BLOCKING, design** (listed constraint `PATTERN-test-stand-ins`). `internal/gatecli/farm_test.go` (`writeSenderRecord`, `TestChoosePeerFarm`), `internal/testkit/farmkit/probes.go` (`PolicyFile`, `WritePolicy`)
- **Summary:** tests hand-write `peerengine`'s record and policy instead of using its writers.
- **Rule broken:** "A record of another module is written by that module's own writer", and a kit "holds no stand-in for a module".
- **Instances:**
  - `writeSenderRecord` calls `state.WriteJSON` with a hand-built `peerengine.Record`.
  - `TestChoosePeerFarm` writes `"not json"` as a record. The rule says malformed content is tested in the parser's own package.
  - `farmkit`, `connection_test.go` (`kitPolicy`) and `serve_test.go` (`options`) marshal hand-built policies.
- **Fix is reachable:** `MakeOffer`, `Approve` and `SetServing` can write these with a `releasekit` key, as `peercli/cli_test.go` already sets up.
- **Note:** card 9 directs `writeSenderRecord`, but the constraint wins.

**F7. BLOCKING, consistency** (listed constraint `PATTERN-daemon-wakeups`). `internal/farmserve/connection.go` (`reportQueue`)
- **Summary:** the policy recheck is an unbounded wait at a fixed 5 s that never backs off while idle. It is also missing from the pattern's list of unbounded waits.
- **Rule:** "Unbounded wait wakes at most once a second and backs off while idle."
- **Mitigating:** it spawns nothing, and the pattern already lists some fixed-period loops, such as the farm heartbeat. Listing this one with its reason may be enough.

## Tool calls
1. Grep of docs, contracts and patterns for `gate.farm.ssh`, one-farm and start-log wording: the context held only the diffed doc hunks.
2. Grep of `hubview` and `gatecli` for queue report readers: the manifest had no `hubview` code.
3. Grep for dialer keys, store directory names and the start-script prefix: it lacked the other users in `farmserve`.
4. `hubview/farm.go` around the queue merge and `ramroot.go`'s sweep: neither was in context.
5. `docs/gate-farm.md` setup and SSH transport passages, and a slot grep: these passages were not in the diff.
6. Grep for credential directory and `lym peer` mentions: needed to find descriptions of what the directory holds.

No throwaway repositories created.
