```yaml
lens: code-correctness
outcome: reported
```

Task: run each function and branch the diff changes against one concrete case, including failures (lens code-correctness).

**Cases run**

`lymnet/peerservice/farmconn.go`

| Function or branch | Case | Result |
|---|---|---|
| `requestFarm` | link ends; context expires while queued | correct; a request left in the queue is harmless |
| `sendFarmRequests` | second of three sends fails | correct; the link ends and waiters leave on `l.done` |
| `takeFarmRequest` | no farm server, bad JSON, empty origin, 65th origin | correct |
| `takeFarmRequest` | rate bound with many failing hubs | not correct, finding 4 |
| `keepPairing`, `forgetPairings` | nil map, 64 held plus a known key | correct |
| `dialAsFarm` | second request while opening; `ConnectFarm` fails; `dialFarm` fails | correct; the guard is cleared and the local end closed |
| `dialFarm`, `nameFarm` | entry gone, no login, dial error, other key, refusal, older build | correct; the connection is closed on each path |
| `farmAddress` | proxy hides the source and no node matches | correct |
| `answerFarm`, `localEnd` | unread record, not joined, login not admitted, no pairing, `ConnectFarm` fails, verdict send fails | correct |
| `sendingHub` | two hubs share one origin | not correct, finding 1 |
| `carryFarm`, `end`, `relay`, `endFarm` | replaced entry, context already cancelled, either end closing, wrong frame type | correct; both ends close, `done` closes once, no cycle of waits |
| `endFarmsNotHeld`, `endFarmsNotAdmitted` | unread record, zero address over SSH | correct |

`lymnet/peerservice/farmkeep.go` and `link.go`

| Function or branch | Case | Result |
|---|---|---|
| `failed`, `settleFarm` | zero wait, wait at the ceiling, connection of 29 s and of 30 s | correct |
| `openFarms`, `tryFarm` | error, asked and plain success; no links; unread record | correct pacing; the minute recheck wakes it |
| `openFarms` | two hubs share one origin | not correct, finding 1 |
| `farmHubs` | failed read | correct; keeps the held list until the next recheck |
| `openFarm` | listener down, asked, dial fails | correct |
| `takeFrame`, link frame | `Farms` turns from false to true | late, finding 2 |

`lymnet/farmserve` and `cmd/lym`

| Function or branch | Case | Result |
|---|---|---|
| `ConnectFarm`, `openFarm`, `readLine` | first directory dead, refusal, EOF, over-long line | correct |
| `listenFarms`, `acceptFarms`, `takeFarm` | stale socket file, accept error, wrong user, bad pairing | correct |
| `checkConnector` | policy file missing | correct; falls back to the directory's owner |
| `hubOf`, `take` | first connection; one replaced while waiting; failed handshake; new token | correct |
| `probeSwaps` | no swap; ahead of the unit with and without the controller; own user; farm user | correct |
| `swapLimited` | `0::/`, `0::/../..`, cgroup v1 only, limit on an ancestor | correct |
| `limitsSwap`, `OwnUserServer` | missing file, old unit text, no user bus, active unit | correct |
| `limitsSwap` after a failed reload | file new, loaded unit old | not correct, finding 3 |
| `hubFactsReader.Hubs` | farm off, no token, unread config | correct |

**Findings**

1. **MEDIUM, `design`, `lymnet/peerservice/farmkeep.go:120`.** Two farm-enabled hubs of one machine with the same origin share one connection key, so the second never gets a farm connection and nothing says so.
   - The key is `{peer, origin}`. `openFarms` starts a try for the first hub, and the second then meets `try.opening`, `try.next` or `d.farms[key] != nil` (lines 121–141).
   - If the first hub's listener is down, its failed tries set the shared wait. The first hub is again first when the wait ends, so a second hub whose listener runs is starved too.
   - `sendingHub` also takes the first match (`farmconn.go:399`), and `keepPairing` holds one pairing per origin.
   - `cmd/lym/hubfacts.go:63-82` returns both hubs, with no duplicate check or warning.
   - I did not find a rule that forbids two such hubs. My search covered only a few phrasings.
   - Fix: key by hub name as well, as `servedHub` does, or report the second hub.

2. **LOW, `design`, `lymnet/peerservice/link.go:319`.** A link frame that newly says the peer farms does not wake the keeper.
   - `farmingLinks` filters on `open.latest().Farms` (`farmkeep.go:199`), which only `setLatest` changes, and that branch returns without `wakeFarms`.
   - The offer branch does wake it (`link.go:298`). By the doc of `writeLink` (`link.go:345`) the offer goes out before the link frame, so that wake can still read the old value.
   - The connection then waits for the next wake, at most the one-minute `statusRecheck` (`discovery.go:27`).
   - Fix: call `wakeFarms` after `setLatest`.

3. **LOW, `design`, `lymnet/farmserve/units.go:169`.** `limitsSwap` trusts the file on disk, which can differ from the unit systemd has loaded.
   - `Keep` writes the file and then runs `daemon-reload` (lines 146–151). If the reload fails, the next `Keep` finds the text equal and never reloads.
   - With an older unit loaded and swap on, `OwnUserServer` passes `AheadOfUnitFlag`, the probe passes, and systemd starts the unit without the limit. The server's own probe then refuses, but the start reports success, because `Start` returns before that failure (lines 183–184).
   - The write-then-reload order in `Keep` may predate the diff; the reliance on the file is new.
   - Fix: ask systemd for the loaded value, or its `NeedDaemonReload`.

4. **LOW, `design`, `lymnet/peerservice/farmconn.go:117`.** With about 24 or more hubs whose connections all fail after the request is sent, the sender's own retries pass the peer's rate bound, and the peer ends the link.
   - `openFarm` sends the pairing on every try (`farmkeep.go:177`), and tries fall at about 0, 1, 3, 7 and 15 s.
   - 24 hubs make 96 requests by 7 s, against 64 + 4×7 = 92 admitted.
   - The link carries mail and releases too. It recovers once the waits reach the ceiling.
   - `maxPeerPairings` allows 64 hubs, so the count is within the stated bound.

**Not settled:** whether the context `takeFrame` hands to `takeFarmRequest` lives as long as the link or the service. That decides whether a connection opened by `dialAsFarm` ends when its link drops. I had no calls left to check.

**Tool calls (6)**
1. `farmconn.go`: my context held only a summary, not the code to step through.
2. `farmkeep.go`: same reason.
3. `servedhub.go` and `farmsocket.go`: same reason.
4. `probe.go` (swap part) and `unitstarts.go`: same reason.
5. `link.go` `takeFrame`, the wake calls and `units.go`: the code around `setLatest` and `Keep` was only summarised.
6. `hubfacts.go`, the base's `exchange.go` origin lines and a search for shared origins: needed to see whether duplicate origins are filtered or forbidden.

I created no throwaway repository and changed no file.
