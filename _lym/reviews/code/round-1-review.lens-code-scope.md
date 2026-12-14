```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each diff change to a decision and each decision to the changes that build it.

**Per change → decision (card)**

| Change | Traces to |
|---|---|
| `lymdirs`: `lym-host`, `tenter-git` (c1) | D7 |
| `gitexec`: `Wrap`/`RunWrapped` under freeze (c2) | D7, added "Wrapped host-git runs stay under the freeze" |
| `gitexec`: `StopReflogs` (c2), called from `loomcli/brokerrun.go` | added "no reflog / no planted link" |
| `gitexec` `checkedResult` | forced by `RunWrapped` |
| `gitrepo`: confined and git-dir handles, plumbing, try-locks, leased push under held locks (c3) | D7 |
| `gitrepo/push.go` trace and error helpers, doc edits | forced |
| `gitrepo.MergeTree` private object directory (c4) | D10 |
| `tenting/hostgit.go`, `hostgitpolicy/grants.yaml` (c5) | D7 |
| `tenting` `CodeStoreEnv`, `WorktreeEnv`, `InCodeStore`; `tentaccount.go` (c11) | D3 step taken by Goal, for D10 |
| `fabriccore` own-branch mode, `PairOwnBranch` (c6, c7) | D6 step taken by Goal, for D10 |
| `fabriccore/hostrun.go` rules (c6) | D7, D10, added floor and no-link entries |
| `fabricengine` `hostgit.go`, `tentfile.go`, `destroy.go` primitives, sweep (c7) | D7, added floor and no-link entries |
| `destroygate.go` move, lowered ratchet entry | forced (`destroy.go` may only shrink) |
| `fsx/below_*`, `lock` no-follow | D7 |
| `fabricengine` `hostmerge.go`, edits to `merge.go`, `commit.go`, `mergestate.go`, `index.go`, `runners.go` (c8) | D10, added no-link entry |
| `state.EncodeOver` | `Pattern-Departure: PATTERN-tolerant-records` |
| `strandbroker` kinds, admission, join keys; `PATTERN-strand-broker` (c10) | D10, added strand-broker entry |
| `shuttleengine` `GatedArgs`/`RunKindWith`, broker client (c9) | D10 |
| `webstercli` reset in tent and on host, `websterengine` wrapped `Git` and no-follow state/report/lease, `claudeengine` no-follow audit, `runplan` (c12) | D10, D7 |
| `hostreset.go`, `remoteonly.go`, `pushanchored`/`pairteardown` `RecordsBranch` (c12) | D10 (own branch only) |
| `pushcheckout.go` move, lowered ratchet entry | forced |
| `PATTERN-tent-exits` | D10 (declared change) |
| `PATTERN-lym-files` | D7 (declared change) |
| `loomcli` two runner arms and log line (c13) | D10, added "runner logs each operation" |
| `fabriccli` tent guard and routed merge steps (c14) | D10 |
| `cmd/lym/main.go` `InstallBrokerDial` | c14, `Pattern-Departure: PATTERN-test-isolation` |
| Shed driver guide line | D10 |
| `role-benches.md` line | forced by the D10 refusal |
| `beamcli` no fetch in tent (c15) | D10 |
| `creelcli` daemon sweep (c16) | D7 |
| `cmd/lym` guard and allowlist rows, `lymbin` tenter helpers, tests (incl. c17) | forced or test support |

No change is unrequested.

**Per decision → changes**

- **D7:** built by c1, c2, c3, c5, c7, c16, the `fsx`/`lock` no-follow access, c12's confinement and no-follow reads, and `PATTERN-lym-files`.
- **D10:** built by c4, c8–c15, c17, the shed guide line and `PATTERN-tent-exits`. One clause is only partly built (finding 1).
- **D3 and D6 steps:** built by c11 and by c6/c7.
- **Added, strand-broker pattern:** built by c10, and the text matches the declared line.
- **Added, wrapped runs under freeze:** built by c2.
- **Added, floor from the caller:** built by c6/c7. The reset passes no floor.
- **Added, runner logs:** built by c13.
- **Added, no reflog / no planted link:** built by c2, c7, c8, c12 and c13.

**Findings**

1. **MEDIUM, design. `internal/fabricengine/hostgit.go`, `HostGit.ResetMoving`: a failed compare-and-swap on the host reset names no way forward.**
   - With no push made (push skip set, or origin holds no such branch), `moveOwnRef`'s error is returned bare. It is `gitrepo.UpdateRefFrom`'s "the ref moved since its old value was read: …".
   - `webstercli/reset.go` prints it as `webster: reset --to report-head refused: …`.
   - D10 names exactly this refusal ("the compare-and-swap from that tip refuses when the branch moved meanwhile") and then says "Any other refusal names the operator's `lym webster reset --to report-head` from a host shell as the way forward."
   - It is also a refusal reachable through a webster verb with no `way forward:` clause (`PATTERN-refusal-way-forward`). No test reaches it, so it is not BLOCKING.
   - Evidence: `hostgit.go` `ResetMoving` (`if pushed { … } return err`), `gitrepo/ownbranch.go` `UpdateRefFrom`, `webstercli/reset.go` (`moveErr` branch).

**Outside my lens, for the handler:** `internal/fabriccli/tented.go` builds a shuttle runner (`reedengine`, `shuttleengine`, `shuttleengines`, `strandbroker` imports). `PATTERN-fabric-boundary`'s "Fabric isolation" says fabric, `fabriccli` included, learns nothing of shuttle and that its imports above fabric are never extended. Card 14 prescribes this, but the constraint outranks the card.

**Tool calls:** none. No throwaway repositories created.
