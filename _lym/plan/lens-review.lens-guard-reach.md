```yaml
lens: guard-reach
outcome: reported
```

Lens: guard-reach. For each guard the cards add, I traced whether a real entry point can reach the state it guards, and whether the guarded site recurs unguarded.

1. **BLOCKING — Card 9, `resolvePeer` (D1, D3): a tented gate call can never read the sender record, so every agent's farm run stays here.**
   - Card 9 resolves the peer in `runTest` through `peerengine.ReadRecord` under `peerengine.UserDirs()`, and Card 1 puts that record at `~/.local/state/lym/peers/peers.json`.
   - The tent's read allowlist names only listed entries of the state dir: the hub dirs, `hubs`, `hubs.json`, `hubs.lock`, `claude-accounts`, `git-hooks` and so on (`internal/tenting/agentpolicy/grants.yaml:212-240`). It has no `peers` entry.
   - `state.ReadJSON` also takes the record's lock file.
   - Card 9 makes an unreadable record count as `PeerNoneApproved`. Inside a tent the "approved" state can therefore never occur, and an approved peer is never used by a tented call.
   - No card lists a `grants.yaml` entry, read-only, never one under `lym-credentials`. No card reads the record without the lock, or says the tented case is accepted.

2. **BLOCKING — Card 7 with Cards 8 and 9 (D4): once a refusal reaches the listener, nothing clears it after the operator lifts it.**
   - Card 7 has `dialer.serveRuns` send `connection.queueReport` only where today it sends the scheduler report: at connect, and when the scheduler's watchers fire (`internal/farmserve/connection.go:107-116`, `scheduler.signalWatchersLocked`).
   - A rewrite of the policy file, such as `serve on` or a re-approval, signals no watcher.
   - Card 9 makes `listenerLeaser.Farm` return an error while `Queue.Refusal` is set, so the call never sends a lease request. Requests are the only route by which this peer's own traffic would reach the scheduler.
   - So the stale refusal holds until another peer's or hub's lease changes the scheduler, or the connection is remade. Runs stay here after D4's way forward has been taken.
   - The reverse case has the same cause. A `serve off` or revoke made while the farm sits idle is not reported to the listener until some scheduler event. This is D4's "reports that peer's listeners a refusal cause".
   - Fix direction: send the report again on a policy change, by watching the file or by rereading it on a timer within `serveRuns`, or have `listenerLeaser.Farm` not bar on `Queue.Refusal`.

3. **MEDIUM — Card 7, admission (D4): a request admitted before `serve off` or a revoke, still waiting for a slot, is granted after it.**
   - `connection.admit` runs only in `requestLease`.
   - `scheduler.grantHeads` (`internal/farmserve/scheduler.go:180-245`) grants queued heads without rereading the policy.
   - A request that is queued but not yet granted is a new lease under D4 ("takes no new lease ... while a running one finishes"). Card 7's guard sits at the request site, while the grant site, where the lease actually starts, stays unguarded.
   - Card 7 says only that "a lease admitted before a revoke ... keeps its grant", but a queued request holds no grant yet.

4. **LOW — Card 7, `pairingKey` (D4): the `<peer>--<hub>` key can collide.**
   - `checkServable` admits any plain base name for `Peer` and `Hub` (`internal/farmserve/pairings.go:38`), and both may contain `--`.
   - Peer `a--b` with hub `c`, and peer `a` with hub `b--c`, map to the same file and dialer key. One silently replaces the other: `server.join` takes the `d.replace` branch (`internal/farmserve/serve.go:393`).
   - Card 7 adds no rule refusing `--` in either name, and uses no separator that a plain name cannot hold.

Tool calls:
- Read `internal/farmserve/handoff.go:170-200` (`answerHandoff`), to see whether the handoff path runs `checkServable` before `join`. My context did not hold that file.
- Read `internal/tenting/agentpolicy/grants.yaml:200-240`, to see which state-dir entries a tent may read. My context held only the subagent's file list.
- Grepped the `execution` constructors in `internal/gatecli` and read `run.go:105-120`, to check whether a second constructor skips Card 9's peer resolution. My context did not hold `run.go`.
