```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: for each change in the diff, find what it forces outside the lines it touches, and report any member left wrong.

**Per change, the set found:**
- **`PeerSetupRevision` 1 → 2** (`lymnet/peerengine/setuprecord.go:20`).
  - Readers: `setup.go:347` renders it; `start.go:177` `staleSetupReason` compares against it; `peerengine_test.go:700` asserts `revision=2`.
  - `sshd_integration_linux_test.go:229` uses `KeysDropInRevision`, not this constant, so it is unaffected.
  - The doc at `gate-farm.md:47-48` says `lym peer start` names the setup as lacking. Covered.
- **`netdirs.FarmReleaseShareDir` / `ReleaseShareLymName`.**
  - Users: `peerengine/dirs.go:52`, `setup.go:364`, `farmserve/modes.go:452`, `sharedrelease.go`, `lymrelease/share.go`.
  - Docs: `gate-farm.md:233` and the new section.
  - `pattern/` names no `/var/lib/lymfarm-*` directory, so nothing there needs an edit. Covered.
- **`peerengine.Dirs.ReleaseShare`.**
  - Production goes through `UserDirs` (`internal/netstate/netstate.go:29`).
  - Test literals in `farmkit/peers.go:124`, `farmserve/peerservice_test.go:31`, `sshd_integration_linux_test.go:42`, `peerservice/discovery_test.go:44` and `peerengine_test.go:51` leave it empty, so they share nothing. That is the intended test behaviour. Covered.
- **`Options.ReleaseShare` and its `-test-root` clear** (`modes.go`): read only in `serveStored`. Covered.
- **`PeerService.Release` and the share at each sync.**
  - `farmserve/doc.go` and the `RunPeerService` doc are updated.
  - `pattern/PATTERN-daemon-wakeups.md` describes the peer service's sync loop, and the loop's timing is unchanged. Covered.
- **`followInstalled` refactored into `followRelease`, plus the new `followShared` wait** (`sharedrelease.go:18-25`).
  - `pattern/PATTERN-daemon-wakeups.md:200-203` lists every unbounded wait.
  - It lists the own-user server's read in `installedrelease.go` but has no entry for the farm-user server's read of the share in `sharedrelease.go`. That wait also differs: it never returns, and a take can spawn a probe. **Not covered → F1.**
- **The `incomingUpdate.shared` flag and the nil-`conn` handling in `begin`, `await`, `dropUnpinned` and `giveUp`** (`update.go`).
  - Every `p.conn` use in `update.go` was checked:
    - `:317` is the receive path only.
    - `:394`, `:428` and `:464` are guarded.
    - `:476` (`leave`) compares against a non-nil connection.
  - `blockBehindPending` (`:283`) reads only `release`.
  - The farmserve Update doc covers the shared path. Covered.
- **`keepsPreviousBinary` extracted** (`push.go`): callers are `storeRunningRelease` and `takeShared`. Covered.
- **`lymrelease.Share`**: the doc in `lymrelease/doc.go` is updated, and `peerservice.go` is the only caller. Covered.
- **PATTERN `lym-release` clause** (`pattern/PATTERN-lym-release.md:41-45`).
  - It names the two new tests, and both exist under those names in the diff.
  - The `PATTERN.md` index line for that entry is still accurate.
  - The directive declares no PATTERN changes, so there is nothing to check under "Declared PATTERN changes landed". Covered.
- **Docs saying "only by a caller's push"**: `gate-farm.md:116`, `:308-309`, `farmserve/doc.go` Update and `serve.go` `BuildID` are all updated. No other doc carries the old claim. Covered.
- **Commit messages**: `ea0c4e58` has no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer and needs none. Its claims match the diff. Covered.

**Findings:**

- **F1 — MEDIUM — consistency**
  - Location: `pattern/PATTERN-daemon-wakeups.md:200`, the list of unbounded waits.
  - Summary: the diff adds a new unbounded wait, the farm user's server reading the release share in `lymnet/farmserve/sharedrelease.go:18-25` through `followRelease`. The wait-list in `PATTERN-daemon-wakeups` gets no entry for it; only the own-user `installedrelease.go` read is listed.
  - How the new wait behaves:
    - It waits from five seconds, doubling to a minute.
    - A watch event on the share also wakes it.
    - It never returns while the server serves.
    - A take that starts an update spawns one probe.
  - Evidence: `pattern/PATTERN-daemon-wakeups.md:200-203`, plus diff 002 at `sharedrelease.go` `followShared` and `installedrelease.go` `followRelease`.
  - Fix: add a list entry for the farm user server's read of its machine's release share in `lymnet/farmserve/sharedrelease.go`, stating that wake behaviour and that it spawns a probe only for an update it takes.

**Tool calls:**
1. Grep for the farm directory paths, `PeerSetupRevision` and `peerengine.Dirs` literals across docs, code and tests, to find the readers and tests of the changed constants and the struct field.
2. Grep the docs and `lymnet` for the old "caller's push" or "setup script again" wording, plus `netstate` `PeerDirs` and `pattern/` `/var/lib` mentions, to find stale statements and the production `Dirs` constructor.
3. Grep `pattern/`, `PATTERN.md` and the docs for `followInstalled`, `installedrelease` and the policy directory, to find rule documents describing the refactored wait.
4. Read `pattern/PATTERN-daemon-wakeups.md` lines 170-215, the list of waits, to check whether the new wait is listed.

I created no throwaway repository.
