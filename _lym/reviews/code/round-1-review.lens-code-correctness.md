```yaml
lens: code-correctness
outcome: reported
```

I reviewed the code-correctness lens: I ran each changed function or branch on a concrete input, including failure paths. Two LOW findings; everything else ran correct.

**Functions and branches, the case I ran, and the verdict**

- `cmd/lym/farmwatch.go` `farmWatchCommand`
  - `peerengine.UserDirs` fails: exit 1, and the setup window retries every 5 s. Correct.
  - `ReadPeerRuns` errors with no server serving: only the error lines show. Correct.
  - No error and no server: the "No farm server" line shows. Correct.
  - Error while a server serves: the error lines, then the rows. Correct.
- `cmd/lym/farm.go` watch routing: `len(args)==1 && args[0]=="watch"` routes; `watch x` falls to unknown and exits 2. Correct.
- `farmServeOptions` and `farmOwnUserOptions` `StatusDir`: test root gives `<root>/status`; own-user gives `<state>/farm-own-user-status`, which overrides the default. Correct.
- `WritePeerRuns`
  - Directory missing: `CreateTemp` fails and the error is returned.
  - Write fails: `Chmod` and `Close` still run, joined error.
  - Rename fails: the temp file is removed by the defer.
  - `proc.StartTime` fails, which only happens off Linux: start `""`, so the reader judges the server dead.
  - Correct.
- `ReadPeerRuns`
  - No dirs: no runs, not serving, nil error.
  - Missing file: skipped.
  - `{` in the file: joined error naming the path, other dirs still read.
  - Pid reused with a different start: dropped.
  - Reader of another user: `/proc/<pid>/stat` is world-readable.
  - The own-user server lives in a new user and mount namespace but the same pid namespace, so its pid matches what the reader sees (`ownuser_linux.go:75`).
  - Correct.
- `PeerRunLines`
  - Not serving: one line. Serving with 0 runs: the idle line.
  - Empty `Slots` give an empty cell; a BEL in the tier is stripped by `printable`.
  - Correct.
- `runProgress` (farmserve)
  - expected 0: elapsed alone. Negative elapsed: clamped to 0.
  - elapsed equal to expected: "100%". elapsed above expected: "over".
  - Correct.
- `readyStatusDir`
  - Farm-user in production (`OwnUser` nil, `StandIns` false): no-op.
  - Own-user with the directory already standing at 0755: `Chmod` brings it to 0700.
  - `MkdirAll` fails: warned, and no record is kept.
  - Correct.
- `keepPeerRuns`
  - The first write is an empty slice, so the empty record is written.
  - An unchanged signal is deduplicated by `DeepEqual`.
  - A failed write sets `current=false`, the next change retries, and the warning is given once per episode.
  - On `ctx.Done` it writes `[]`, skipped when already current and empty.
  - Correct.
- `scheduler.peerRuns`, `freeNumbersLocked` and `grantHeads` numbering
  - 3 slots, grant 1, then grant 2: {1} and {2,3}.
  - Release 1, then grant 1: {1}. This matches the test.
  - Numbers are computed before `head` is appended, so `head` cannot collide with itself.
  - Correct.
- `connectionCaller` and `callerNames`
  - `"neve/LYM#1"` gives (neve, LYM).
  - A hub containing `/` stays whole, because `Cut` splits at the first `/`.
  - An empty `Pairing.Peer` gives `"/LYM#1"`, which is (`""`, LYM). See F2.
- Run masks: a mask is laid only over a path that exists (`namespace_linux.go:46`).
  - Farm-user with a missing status directory: not masked, but no record exists either.
  - Own-user: the directory is made in `serveStored` right after the pairings start, before any lease is granted.
  - Correct.
- `followInstalled`
  - No release directory yet: the watch fails, and each pass retries it while the timer backs off from 5 s to 1 min.
  - Event: waits 1 s, then reads. Events channel closed: set to nil, and the timer carries on.
  - `takeInstalled` false: loops on. `ctx` done: returns, and the watcher is closed.
  - Correct.
- `installedBuild`
  - Not linked: none. No release: none.
  - Verify fails: none, with the error logged.
  - `LymSHA256` equals `BuildID`: none.
  - Installed file hash differs from the manifest, as mid-deploy: none, and the timer re-reads.
  - Correct.
- `takeInstalled`, and `await`/`giveUp` with `installed` set
  - `pending` set or draining: false.
  - `ctx` ends during `await`: `giveUp(p,"")` runs. `p.file.Close()` on nil returns `ErrInvalid` without a panic. `os.Remove("")` gives `ErrNotExist` and is ignored. `refusal` is empty, so the nil `p.conn` is never touched.
  - `useInstalled` always returns a binary, so the `closeAt` on nil `conn` is never reached.
  - `leave(c)` compares `p.conn==c` and nil never matches. `dropUnpinned` and `pendingSerial` guard `release==nil`.
  - Correct.
- `updater.begin` while an installed update is pending: the caller is blocked and refused with a way forward. Correct.
- farmlisten `offer`, `claimOffer`, `nextOffer` and `takeOffer`
  - A second offer while one is taken: queued, replacing the same farm's earlier offer.
  - The holder's loop takes it next. A lost farm's offer is skipped. An empty queue gives the claim up under `mu`.
  - An offer arriving during `fetch.discard`: queued and taken, because the claim is still held.
  - Bad JSON: warned, no claim taken.
  - `offer` runs on its own goroutine (`accept.go:261`), so taking another farm's offer blocks no frame reader.
  - Correct.
- hubview `peerGateRows` and the `gate-runs` render
  - `nil` reader: no group. Reader error: a one-line cause, with the rows that did read.
  - Filter "ended": no peer rows. Compact: all rows.
  - Sorted by name, then start. The template shows "No tier run" only when both groups are empty.
  - Correct.
- hubview farm panel `Render` and `farm.html`
  - The peers and their cause are set before the unpaired early return.
  - `Hubs` 0 gives "runs nothing here".
  - When `ReadFarm` errs, the peers are not shown. See F1.
- viewcli `readPeers`
  - Absent record: `state.ReadJSON` reads it as empty, so no rows and no cause.
  - Unknown `Mode`: empty `Serves`. `Slots` 0 shows as 1.
  - Correct.
- viewcli `readFarm`
  - Peer record bad: cause set, and the machines are still read.
  - No machines: facts carry the peers alone.
  - `FarmMachines`, `LoadConfig` or `TaskSettingChain` fails: returns `FarmFacts{}`, so the peers read are discarded. See F1.
- gatecli setup script step 9
  - No `/home/*/.local/state/lym/hubs/hubs.json`: the glob stays literal, `grep -s` exits 2, so no hub and the window opens.
  - A file holding `hub_path` (the JSON key at `hubregistry.go:44`): no window.
  - Window already open: the `cmd.exe` command line matches the title and the step is skipped.
  - The inner loop's `$code` sits inside a single-quoted PowerShell string, so the outer PowerShell does not expand it.
  - Correct.
- peerengine setup script: `install -d -m 0755 -o lymfarm -g lymfarm /var/lib/lymfarm-status` comes before the server install. It is idempotent and resets the mode on every run. Correct.

**Findings**

- **F1 — LOW, design**
  - Location: `internal/viewcli/farm.go` `readFarm`, the `FarmMachines` error return (diff 013 lines 83–86) and the later `return hubview.FarmFacts{}, err` paths. Also `internal/hubview/farm.go` `Render` (diff 008 lines 160–166).
  - Summary: when the farm machines, the gate config or the task-setting chain fail to read, the peer rows `readFarm` already read are dropped. The panel then shows only the error and no peers.
  - This contradicts the new doc line in the same function, which says peers "carry their cause too, so the hub's switches still show". It also contradicts docs/hub-view.md, which says "every hub's panel lists the peers".
  - Evidence: diff 013 lines 78–86; diff 008 lines 160–166, where `page.Peers` is assigned only after the error early return.
- **F2 — LOW, design**
  - Location: `internal/farmserve/peers.go` `callerNames` and `internal/farmserve/peerruns.go` `peerRuns` (diff 004 lines 531–543 and 689–696).
  - Summary: a run from a pairing with an empty `Peer` gets an empty sending machine in both views. That covers a hub farm paired without the peer policy, since `Pairing.Peer` is `omitempty` (`farmwire/pairing.go:87-89`).
  - Effect: a blank FROM cell in `lym farm watch`, and a " · LYM" label in the `gate-runs` peer group.
  - Separately, on such a farm-user farm no peer setup script ever makes `/var/lib/lymfarm-status`. The server's one-time warning then points at "run this machine's peer setup script again" (diff 004 lines 511–516), which is not the way forward for a farm that has no peers.

**Tool calls**

1. `sed`/`grep` of `internal/farmserve/update.go` `await`, `giveUp` and `pending` field uses: my context lacked the update paths a `p` with `installed` set reaches, with its nil `conn` and `file`.
2. `grep` of `Masks`, `CLONE_NEWPID` and `ReadRecord`: my context lacked how a missing masked path behaves, whether the server runs in its own pid namespace (which bears on the pid liveness check), and how an absent peer record reads.
3. `grep` of the `.offer(` caller and the `hubregistry` `hub_path` key: my context lacked which goroutine runs offers, and whether the setup script's grep key exists in the hubs record.

I created no throwaway repository.
