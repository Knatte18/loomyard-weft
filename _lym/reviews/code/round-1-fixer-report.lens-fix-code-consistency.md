```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix change set agrees with its surroundings and covers each finding's whole set.

**Unchecked sets:** F1 only. I did not enumerate every fixed-interval wait in the tree that spawns or captures. The new intro no longer says "alone", so the list does not claim to be complete.

**Findings**

1. **MEDIUM**: the F4 rewrite in `pattern/PATTERN-peer-join.md` ("the machine dials no peer of that status"), with its twins in `lymnet/peerservice/doc.go`, the `Discovery.Run` comment in `discovery.go` and `docs/gate-farm.md`.
   - **Summary:** a stale status stops only the discovery round's dials. Farm connections and relay legs over a kept tailnet link still dial that peer's tailnet address.
   - **Evidence:**
     - The stale branch of `refresh` returns without calling `closeLinksNotAdmitted`, so tailnet links stay.
     - `dialPeer` (`lymnet/peerservice/farmconn.go`, default branch) calls `dialFunc` on `farmAddress`.
     - `farmAddress` returns `open.remote` when `open.dialled || !d.HiddenSource`, without reading the status. The stale case arises with `HiddenSource`, so this covers every link the machine dialled itself.
     - Neither `farmkeep.go` nor `relay.go` checks `currentStatus` or `ErrStaleFeed`.
     - `dialLeg` (`relay.go`) takes the same `dialPeer` path.
   - **Possible wording:** "discovery's rounds dial no peer over the tailnet", or name the exception: a link the machine already holds may still be dialled beside, for farm and relay connections.

No other findings. The searches found no remaining twin of the changed F2, F5, F7 or F8 sentences. For F6 they found no further production `os.Executable` caller under `tools/`, `contracts/` or `docs/`.

**Tool calls**
- grep for stale-feed statements across the tree: my context held only the `dials no one` hits.
- grep for `llm` tag, display-only, allowlist and `os.Executable` twins: earlier searches skipped `tools/`, `contracts/` and most of `docs/`.
- grep for twins of the config-layer, executable and leaf claims: not searched before.
- grep of `farmkeep.go`, `farmconn.go` and `relay.go` for stale-status checks: my context showed only parts of the first two and of `relay.go`.

I created no throwaway repository and changed nothing.
