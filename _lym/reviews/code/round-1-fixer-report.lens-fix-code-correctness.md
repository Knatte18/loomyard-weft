```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code this round's fix changed (`pending.go`, `learn.go`, `join.go`).

no findings

What I traced, from the files already in context:

- **Lock order:** `DiscoveryKey`, `keepPeerKey` and `copyPeerKey` all take the pending lock before the key lock. No path takes them the other way round, and none takes the pending lock twice.
- **`LearnPeer`:** an unchanged entry still only unmarks. A changed or new one makes the key and unmarks in one update.
- **`AdmitPeer` and `Join`:** a refused admission or a failed join now leaves existing marks in place. A found machine whose key another entry holds keeps the mark on the found name, which does no harm: a later rename overwrites that key with the entry's key.
- **Failed removals:** `dropMarkedPastCap` keeps the failed mark, and `DiscoveryKey` and `markProved` store the marks and then return the error.
- **Tests:** the fix added none.

I made no further tool calls and created no throwaway repositories.
