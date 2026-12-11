```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. For each function and branch the diff adds or changes, run concrete cases through it.

**Case list**

- `firstAncestor` (identity.go): ran peer pid 0 (no walk, so no match), a peer that is itself a pane (matched at depth 0), a parent that cannot be read (walk stops, no match), and a pid that is its own parent (walk stops). Correct, and it behaves the same as the loop it replaced.
- `paneOfPeer` refactor: ran a strand that is not live, a live strand with `PanePID&lt;=0` (sets unreadable and keeps walking), and a peer in a pane. The returns match the old code, because `panes` holds only non-nil entries, so `panes[pid] != nil` is the old `ok`. Correct.
- `checkTentedPlacement`:
  - Same strand in reed's state and the records: passes.
  - Several records name the pane and one of them is the stated strand: passes.
  - Peer in no pane: `stated==""` and no names, so it passes.
  - Reed's state renames the pane to the orch while the record says alpha: refused.
  - The attacker strips its own reed.json entry and the record still binds the pane: refused.
  - Reed's state names the pane and no record binds it: refused.
  - Peer pid 0: passes.
  - Passing nil for `strandsErr` to `paneOfPeer` is sound, because `resolveSender` already refuses whenever `strandsErr != nil`: `paneOfPeer` then gives a nil pane plus an unreadable string, which is refused at identity.go:88.
  - Both ancestor walks run over pane pids of one reed server, and those cannot nest, so they cannot match different ancestors.
  - The logic is correct. The way forward in the no-record branch is wrong (F2).
- `resolve` (server.go:331-339):
  - Nil Tenting: the check is skipped. Production always wires `newHubTenting` (creelcli/daemon.go:115), so this is no hole.
  - `PlacedPanes` error: wrapped and refused, so it fails closed.
  - Placement refused: returns before `peer.gone()`. A reused pid gets refused either way.
  - Reed server not running: the listing is empty, `strands` are not live, and `stated` is empty with no names, so the peer passes. That is consistent.
  - Correct for posts, but the refusal covers every resolved verb (F1).
- `hubTenting.PlacedPanes` (creelcli/tenting.go): ran failures of `NamedWorktree`, `wireReed`, `ListServerPanes` and `ScanStrandIdentities`. Each returns an error, which `resolve` turns into a refusal. Correct.
- `placedPanes`: ran nil bindings and nil records (empty result), a record with a nil Binding (skipped), a record matching the id but not the pid (skipped), and a record matching the pid but not the id (skipped). Correct.
- Test rows:
  - `TestDaemon_TentedSenderMail` gives each row its own `tentingFake` pointer, so the per-subtest change to `placed` races nothing.
  - Reading the journal through `OpenStore` after `daemon.stop()` checks the same `posted` count as before.
  - The `identity_test` rows match the branches above.
  - Correct.

**Findings**

1. **LOW, design.** Location: internal/creelengine/server.go:331-339. The placement refusal runs in `resolve`, so it refuses every resolved verb (inbox, log, read), not only posts. A tented strand with no identity record loses all of creel, including reading its own mail. That covers strands started before records existed, and strands whose record write failed, since that failure only warns. Evidence: server.go:298-302 (`resolve` runs for every non-hub, non-broker verb), reedengine/identity.go:128-130 (a failed record write is logged at Warn, so the strand has no record), and the test comment at tenting_test.go:285 ("A sender refused at placement is refused every verb").
2. **LOW, design.** Location: internal/creelengine/identity.go:225. The no-record way forward says "end %s and start it again, which writes its record". But reed writes the record only at the strand's add, "never at a resume, replay or relaunch", so a relaunch or resume leaves the refusal in place. The message should name removing and re-adding the strand. Evidence: reedengine/identity.go:22-23 (`StrandIdentity` doc) and identity.go:116-127 (`writeStrandIdentityLocked`, the only writer).

Out of my lens, one sentence: a tented process that double-forks out of its pane's ancestry (no pid namespace) is placed in no pane. That case passes both the old and the new check, so it predates this diff.

No throwaway repositories created.

Tool calls:
- grep for where `Tenting` is wired in production, and a read of `writeStrandIdentityLocked`. My context lacked both: whether `Tenting` can be nil in production, and which record writer sets `Socket`.
