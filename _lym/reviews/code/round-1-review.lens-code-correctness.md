```yaml
lens: code-correctness
outcome: reported
```

I'm reviewing the correctness of each function and branch the diff adds or changes (the code-correctness lens).

## Each function or branch, the case run, and the verdict

**`readPeer` (`internal/farmlisten/peer_linux.go:20`)**
- **A non-unix conn:** it returns an error, the caller counts the peer as tented, and pid 0 goes to the placement. Correct, and fails closed.
- **A failed credential read:** it returns `socketPeer{}` with an error, pid stays 0, and the call is refused at placement. Correct.
- **The listener's own namespace link cannot be read:** it returns pid with an error, the peer counts as tented and goes to placement. That matches creel.
- **The peer exited and was reaped before the read:** reading `/proc/&lt;pid&gt;/ns/net` fails with ENOENT, the peer counts as tented, and the placement walks only `[pid]`, finds no pane and refuses. Correct.
- **The peer exited and its pid was reused before the read:** the namespace link of the new process is compared. If that process is on the host, the peer is judged untented and nothing is checked. **Wrong; finding F1.**
- **A live peer in the listener's namespace:** judged untented, so its worktree is not checked. Correct by design.

**`readPeer` off Linux (`peer_other.go`)**
- It returns untented for every peer, the same as creel's `peer_other.go`. Correct.

**`peerRefusal` (`internal/farmlisten/socket.go:291`)**
- **Peer read fails:** it logs, sets `tented=true` and goes on with whatever pid it has (0 or the real one). Correct.
- **Untented peer:** returns "" and the lease goes ahead. Correct.
- **`PeerWorktree` is nil:** returns a refusal with a way forward. Correct.
- **`PeerWorktree` errors:** returns "…cannot be placed: &lt;err&gt;", and the broker's refusal text carries its own way forward. Correct.
- **Same worktree written differently** (own `/hub/a`, lease `/hub/a/`): `filepath.Clean` makes them equal. Correct.
- **Lease worktree `""` and own `/hub/a`:** `Clean("")` is "." and differs, so it is refused. Correct.
- **Own `""` (a record with no worktree) and lease `""` or `"."`:** both clean to "." and match, so the lease is accepted. **Questionable; finding F3.**
- **Same directory under a symlinked path in place of git's real path:** refused. Both sides normally resolve symlinks (lymcwd and `git worktree list`), so I found no failing case. Correct.
- **Its place in `serveClient` (`socket.go:172`):** it runs after the protocol check and before `admit`, so a refusal leaves no client admitted. Correct.
- **Timing of the peer read:** the peer is read only after the first message arrives, so the caller decides how long the gap from connect to read lasts. This feeds into F1.
- **A placement that hangs (tmux without a timeout):** `serveClient` blocks; a caller that leaves cancels ctx, but the placement takes no ctx. **Finding F2.**

**`Placer.Worktree` (`internal/strandbroker/placer.go:29`)**
- **pid 0:** `ancestryOf` returns an empty list, `Place` finds no pane and refuses. Correct.
- **`primeLocation`, `hostReed` or `gatherPlacement` fails:** the error is returned and `peerRefusal` refuses. Correct, and fails closed.
- **The pid was reused by a process in another strand's pane:** the ancestry walks into that pane and the other strand's worktree comes back. **Wrong; part of F1.**
- **A record whose anchor lies in no listed worktree** (its worktree was removed): `rootOfAnchor` gives back the anchor itself (`handlerfacts.go:137`), so the root is a path below no worktree. The comparison only fails closed for the peer, so it is harmless.

**`ancestryOf` (`placer.go:94`)**
- **pid 1 with parent 0:** the result is [1], and the loop stops because `0 &gt; 0` is false. Correct.
- **A cycle:** stopped by the `seen` map. Correct.
- **Behaviour against the handler's old method:** identical. Correct.

**`gatherPlacement` and the `facts()` refactor**
- I compared the steps one by one: the error messages are the same and the pane list is the same. One change: `Panes` is now nil where it used to be an appended slice, and the old code also left it nil when there were no bindings, so nothing changes. Correct.

**`primeLocation` and `hubWorktrees` (now free functions)**
- The bodies are unchanged. Correct.

**`runFarmListen` wiring (`internal/gatecli/farm.go:225`)**
- It passes `Placer{HubPath, ParentPID}.Worktree`. A tented `lym gate farm listen` run would compare namespaces against the tent's own, but the comment there asserts the listener runs outside every tent. Nothing on this path enforces that: the other farm-listener starts call `RefuseHubDaemonFromSession` (`pair.go:162`, `pair.go:522`, `farmssh.go:575`), and `runFarmListen` does not. **Finding F4.**

**Test helper `dialAndHandOver` / `dialFromTent`**
- The read loop retries on EINTR and returns on EOF or an error. The cleanup closes `testEnd` and then waits on the peer. If `Recvmsg` fails, `t.Fatalf` runs and cleanup still closes the end, so the peer exits. Correct.

## Findings

**F1 — MEDIUM, design. `internal/farmlisten/peer_linux.go:20` (`readPeer`), used from `socket.go:291` (`peerRefusal`)**
- **Summary:** SO_PEERCRED's pid is read again through `/proc` with nothing holding the process, so a tented caller can slip past the check after its pid is reused.
- **How:** a short-lived tented child connects, hands the connection over (or the parent forks after connecting), and exits. Because the listener reads the peer only once the first message arrives, the caller can wait while the pid is recycled. Its own forks advance the host's pid counter. If the pid then belongs to a host process, the caller is judged untented and nothing is checked. If it belongs to a process in another strand's pane, the caller is placed in that strand and can name that strand's worktree.
- **Evidence:** creel's model (`internal/creelengine/peer_linux.go`) holds the peer by SO_PEERPIDFD. Creel's `resolve` (`internal/creelengine/server.go`, about lines 342–377) polls `peer.gone()` after every read of the peer's process "so a pid reused since never stands for the peer". farmlisten drops both the pidfd and the poll.
- **Fix:** take SO_PEERPIDFD in `readPeer`. Read the peer at accept time. After the namespace read and after the placement, refuse a peer that has exited, using the pidfd poll, as creel does.
- **Severity:** MEDIUM, because the lease worktree only labels the farm's queue report (`internal/farmserve/scheduler.go:373`).

**F2 — LOW, design. `internal/farmlisten/socket.go:172` and `internal/strandbroker/placer.go:29`**
- **Summary:** the placement takes no context and calls tmux with no timeout, and it runs inside `serveClient` before `admit`.
- **Effect:** a hung reed tmux server stalls every tented call's connection. The listener's shutdown also blocks, because `serving.Wait()` (`socket.go:48`) waits on the stuck goroutine. A caller that leaves cancels ctx, but the placement keeps running.
- **Evidence:** `TmuxCmd.output` in `internal/reedengine/overlay.go:138` runs `exec.Command(...).Output()` with no context.

**F3 — NIT, design. `internal/farmlisten/socket.go:308`**
- **Summary:** when the placement answers an empty worktree, `filepath.Clean("")` is ".", so a lease that names `""` or `"."` passes the check.
- **Fix:** refuse an empty `own`.
- **Evidence:** `rootOfAnchor` returns its anchor argument unchanged (`handlerfacts.go:137`), so a record with an empty worktree yields an empty root.

**F4 — LOW, design. `internal/gatecli/farm.go:225` (`runFarmListen`)**
- **Summary:** the new comment asserts the listener runs outside every tent, and the namespace judgement depends on that, but `lym gate farm listen` started directly never refuses a tented start.
- **Effect:** a listener started inside a tent would judge that tent's own peers untented.
- **Fix:** call `hubgeom.RefuseHubDaemonFromSession` in `runFarmListen`, as the other farm-listener starts do (`internal/gatecli/pair.go:522`, `internal/gatecli/farmssh.go:575`).

## Tool calls

1. One grep for exact line numbers in `socket.go`, `peer_linux.go`, `placer.go` and `handlerfacts.go`. My context held the diff hunks but not the post-change line numbers I needed for citations.

I created no throwaway repository.
