```yaml
lens: code-affected-set
outcome: reported
```

Code-affected-set lens: what the diff's changes force on callers, tests, docs, stencils and pattern files outside the lines it touches.

**Per change, the set found**

| Change | Set checked | State |
|---|---|---|
| Declared PATTERN changes (tent-exits, lym-files, strand-broker) | `PATTERN.md` lines and backgrounds | landed |
| Gated kinds, new request fields, "caller text" rule | strandbroker docs, pattern, `TestDecide`, runner switch, client, fake broker | covered |
| Tent env `LYM_CODE_STORE` / `LYM_WORKTREE` | tenter tests, `InCodeStore` readers | covered |
| Tented refusals of fabric and reset verbs | shed driver guide, `role-benches.md`, contracts and plugins naming reset targets | covered |
| `destroy.go`: new ungated executors | `PATTERN-fabric-boundary` chokepoint rule | **not covered** (F1) |
| `fabriccli` broker route | `PATTERN-fabric-boundary` isolation, `PATTERN-fabric-core` seams | **not covered** (F2) |
| `lymbin` pty approval spawn | package doc covered; `PATTERN-test-isolation` | **not covered** (F3) |
| Push under the remote-refs lock | gitrepo docs covered; `PATTERN-gitrepo-client-boundary` | **not covered** (F4) |
| Tented `MergeTree` tree no longer readable | websterengine, `parenttips.go`, `destroy.go` comparisons fine; landing chain | **not covered** (F5) |
| Tented merge envelope | `writeMergeEnvelope` contract, `fabriccli/doc.go` | **not covered** (F6) |
| New refusals reached through webster | `PATTERN-refusal-way-forward` | **partly** (F7) |
| Commit trailers (tolerant-records, test-isolation) | named entries | both accurate |
| `Git`, `Broker`, `RunPush`/`PairPush`, `FileLock`, `RemoteOnlyCommits` signatures | implementers and callers | covered |

**Findings**

**F1. BLOCKING, design.** `internal/fabricengine/destroy.go:1630` (`moveOwnRef`), and also `resetIndexAndWorktree`, `removeMergeState`, `removeTentFile`, `writeDetachedHead`, `replaceIndex`, `pushOwnBranchLeased`.
- These destructive executors run none of the gate checks.
- `pattern/PATTERN-fabric-boundary.md:104-105` says every executor checks containment, ownership, dirtiness and force, with "three exceptions". The diff leaves that text unchanged.
- The diff only reworded the `destroy.go` header, to "the gate's checks, run by each gated one".

**F2. BLOCKING, design.** `internal/fabriccli/tented.go:17-20,62-90`
- `fabriccli` gains imports of `shuttleengine`, `shuttleengines` and `strandbroker`, and builds a shuttle runner itself. At the base, only `anchordeps.go` imported `reedengine`.
- `PATTERN-fabric-boundary` "Fabric isolation" says fabric "gains no import of their packages" (shuttle included), and that `fabriccli`'s imports from above fabric are never extended except by the seam installer's adapters.
- `InstallBrokerDial` is also a second seam installer. Left unset, `brokerDial(loc)` panics on a nil func. `PATTERN-fabric-core` "Seams" allows one installer for required seams and requires `RefuseUnsupplied`.

**F3. BLOCKING, consistency.** `internal/testkit/lymbin/tenter_linux.go:65`
- `ApproveTenter` spawns a copy of `lym` as `tenter` on a pseudo-terminal.
- `pattern/PATTERN-test-isolation.md:191-195` bounds `lymbin`'s `os/exec` exemption to `go build`, running the built `lym`, and starting `lymfarm`. The diff widens the bounds in `lymbin.go`'s package doc only.

**F4. MEDIUM, consistency.** `pattern/PATTERN-gitrepo-client-boundary.md:109-110`
- It still says a push's transfer, "retries included, runs outside the lock".
- `UpdateRemoteBranchLeasedUnderHeldLocks` (`internal/gitrepo/ownbranch.go:216`) transfers under the lock. The diff updated `gitrepo`'s docs, not this background file.

**F5. MEDIUM, design.** `internal/gitrepo/merge.go:153-161` against `internal/fabricengine/landingchain.go:69-83`
- Inside a tent, `MergeTree` now deletes its objects before returning.
- `BuildLandingChain` passes that tree to `WriteCommitTree`. `commit-tree` then fails on a missing tree, where it succeeded before. The caller is the Finalize queue batch (`internal/landingshed/finalize_batch.go:445`).
- `pattern/PATTERN-tent-exits.md:60` says a tented local landing still lands, and `finalize_pr.go:179` shows Finalize can run tented.
- I did not confirm which tented entry point reaches the batch path, since `lym loom step` routes to the host.

**F6. MEDIUM, design.** `internal/loomcli/brokerrun.go:188-190`, `internal/fabriccli/tented.go:123`
- In process, a refused `merge --continue` carries the conflicted paths under `unresolved` (`internal/fabriccli/merge_verbs.go:85-89`).
- The host runner drops `merged.Conflicts` on error, so a tented merge-task writer gets the error string alone.
- This contradicts `internal/fabriccli/doc.go`: "Each prints the envelope it prints in process".

**F7. MEDIUM, design.** `internal/fabricengine/hostgit.go` (`ResetMoving`, the unpushed `moveOwnRef` failure), `internal/webstercli/reset.go` (`resetTented`)
- With no push (push skip set, or origin has no such branch), a branch that moved surfaces to Master as a bare `gitrepo: update-ref …` error with no `way forward:`.
- D10 says any other refusal names the operator's host-shell reset.
- "the recorded answer of the host's reset is unreadable" also has no way forward, against `PATTERN-refusal-way-forward`.

No throwaway repositories created.

**Tool calls (6)**
1. Base-commit `fabriccli` imports, push-round and sole-parser rule text, `AuditForks` implementers: base imports and these pattern lines were not in context.
2. Grep of contracts and docs for reset targets, fabric verbs and caller-text claims: consumers of the changed behaviour were unread.
3. `MergeTree` callers and `writeMergeEnvelope`: how each uses the tree and the envelope was unread.
4. Callers of `BuildLandingChain` and tent checks near them: one hop beyond the manifest.
5. `BuildChain` use in `landingshed`: needed to place the call in Finalize.
6. `loomcli` tented-step routing, the batch-landing code and the tent-exits local-landing text: needed to judge F5's reachability.
