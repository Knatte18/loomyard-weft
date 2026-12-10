```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: for each signature, behaviour and doc the diff changes, I checked what calls, reads or describes it, and whether the diff leaves any of that wrong.

**Per change, the set found:**

- **`fabricengine.Bolt.Sync(lockWait, step)` signature** — covered.
  - Only production caller is `internal/boardengine/sync.go:105`, which is updated.
  - No test calls `bolt.Sync(` or `coalescePush(`; a grep over `internal` and `cmd`, tests included, finds no other callers.
  - `docs/research/weft-main-push-race.md:23` and `docs/benchmarks/test-redundancy.md:583,745` name `Bolt.Sync` and `coalescePush`. Neither claims anything the diff makes false. The benchmark file is a measurement report, which the stale-figure rule exempts.
- **`coalescePush(lockPath, lockWait, step)` signature and error wrapping** — covered.
  - Only caller is `internal/fabricengine/bolt.go:165`.
  - `acquirePushLock` (`internal/fabricengine/pushanchored.go:127-144`) wraps both lock-call errors with `fabricengine: acquire push lock: %w`, so the unbounded path still returns the same message as before.
  - `ErrPushLockBusy` is owed by `IsPushOwed` (`pushanchored.go:51`), and runpusher's `Owed` seam reads it (`internal/runpusher/run.go:172`).
- **`boardengine.Sync` now clears the board's ledger entry** — covered.
  - Callers are `internal/battencli/drive.go:395`, which passes `fabriclayout.BoardDir(location.HubPath)`, and `internal/boardengine/pushreplay_integration_test.go:172`.
  - With `BoardDir(hub)` as the argument, `filepath.Dir(boardPath)` is the hub path. The same convention already exists at `registrysetter.go:174` (`NewMutations(filepath.Dir(boardDir))`).
  - Docs: `boardengine/doc.go` is updated in the diff. `pushledger/doc.go` names no sole writer, and the ledger already has writers outside runpusher (`pairteardown/landingstands.go:113`, `loomcli/prepush.go:158`, `battencli/wire.go:1736`, `battencli/land.go:161`), so no single-writer rule is broken. `runpusher/doc.go:81` ("A level target's entry is removed…") stays true.
- **`pushOwnerCommit` now clears the ledger entry** — covered.
  - Callers are `ownerset.go:180` (SetOwners), `registrysetter.go:187` (RegisterMachine) and `board.go:370`. Each passes the board dir, so the hub path derivation holds.
  - The callers' doc comments make no claim about the ledger that the diff contradicts.
- **`Config.PushLockWait` and `Board.pushLockWait`** — covered.
  - Tagged `yaml:"-"`, so it is no config key and PATTERN-config-key-names does not apply.
  - Production `boardengine.New` callers (`loomcli/pusher.go:209`, `battencli/wire.go:1524`) leave it zero, which means the `StatusPushLockWait` default.
- **`Board.PusherSync` waits a bounded time** — covered.
  - Caller is `loomcli/pusher.go:210`.
  - Doc `loomcli/doc.go:287` ("The board's pusher commits and pushes through Board.PusherSync") is still true.
  - Tests `loomcli/runshub_helper_test.go:82` and `parentpush_integration_test.go:101,120` call it with no lock held, so they are unaffected.
- **`runpusher.nextDue(entry, milestone, now, deps)` signature** — covered.
  - Only caller is `run.go:526`. There is no `export_test.go` or other test reference.
  - `runpusher/doc.go` makes no claim about the clock reads.
- **`fabriclayout.StatusPushLockWait` doc** — updated in the diff, consistent with the new use.
- **Repository rules (PATTERN)** — the rubric's "declared changes" list is empty, so there is no declared entry to land.
  - PATTERN-pair-remote line 36 (the ledger keeps the timing) is still true.
  - Line 47 lists the causes of an owed push; see finding 1.
  - PATTERN-leaf-packages is not broken: `boardengine` newly imports `pushledger`, and `pushledger` stays a leaf (`pushledger/doc.go`, last paragraph).
- **Commit messages and departures** — covered.
  - `Root-Cause:` appears only on c2456fba4.
  - b1a1b32d6 and c4a5f777d describe their diffs.
  - No `Pattern-Departure:` or `Loosened-Check:` trailers.
- **Stencil wording** — no stencil is changed.

**Findings:**

1. **NIT · consistency** · `pattern/PATTERN-pair-remote.md:47`
   - The rule says an owed push happens "on an unreachable origin or a held teardown lock". The diff adds another owed cause: the board pusher's bounded wait for `board.push.lock` running out, which returns `ErrPushLockBusy` and is retried with no record (`internal/boardengine/sync.go`, PusherSync doc; `internal/fabricengine/coalesce.go:37-38`). The rule does not name it.
   - The line was already incomplete before this diff: a pair push's lock-busy failure under `StatusPushLockWait` (`internal/loomcli/pusher.go`, `RunPush{LockWait: fabriclayout.StatusPushLockWait, OwedUnrecorded: true}`) is owed too and is not listed. So the diff extends an existing gap rather than opening one.
   - Evidence: `pattern/PATTERN-pair-remote.md:47`, `internal/fabricengine/pushanchored.go:51`.

No other member of the affected set is left wrong.

**Tool calls:**
1. A grep for callers of `coalescePush`, `Bolt.Sync` and `nextDue`, tests included; plus `pushledger/doc.go`, the `loomcli/doc.go:280-300` span, the `fabricengine/doc.go` mentions, and PATTERN/docs mentions of the ledger and board pusher. My context held only the non-test callers.
2. Read `pushledger/doc.go` in full, grepped docs for sync-age and board-sync wording, and searched docs for `coalescePush`/`Bolt.Sync`. I needed the package doc's claims about writers and the docs that name the changed symbols.
3. Grepped `runpusher/doc.go` for its ledger and due-time statements, and listed the other `pushledger.Update`/`Read` writers. I needed to know whether any doc claims a sole ledger writer.
4. Read `registrysetter.go:170-188`, the `boardDir` signatures, and the production `boardengine.New` callers. I needed to check that `filepath.Dir(boardDir)` is the hub path for every `pushOwnerCommit` caller.

I created no throwaway repositories.
