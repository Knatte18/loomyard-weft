```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced the existing code paths that write or read the state each decision changes.

**Paths traced, per decision**

- **D2, in-process remote URL read** (`remote.*`, "Config and remote URL reads run in-process" in D1's pull paragraph) against `reconcileWarpBinding`'s `git remote get-url origin`: **breaks**. `get-url` applies `url.<base>.insteadOf` from any config layer, global included. go-git's repository-local read does not. The warp-binding comparison then compares a different origin string.
- **D2, in-process remote URL read** against `HubRepoURL` and `HubOriginURL`: survives. Both already read through go-git's `RemoteURL`.
- **D2, config keys limited to `remote.*` and `branch.*`** against `pushclassified.go`'s `git config --get lym.primeRecordsBranch`: survives. The key is outside the in-process set, so it stays a spawn under D4's typed read.
- **D2, "one `git status` per side and phase"** against the destruction gate's live probe: **breaks**. `checkPathDirtiness` → `worktreeDirty` is reached from `resetHardTo`, which `Fabric.ResetHard` calls. D3 keeps that probe "as today", so it runs a second status on the same side in the same phase.
- **D1, pull's fast-forward cap of 10** against that same gate probe on the code side's reset: **breaks**. The listed processes omit it.
- **D3, gate "checks … as today"** against the ownership probes in `resolvePathOwnership` (`isRegisteredLinkedWorktreeIn`, `isAnyWorktreeOf`): survives. Those are live reads the gate keeps.
- **D7, lock-wait hook extended to the remote-refs lock** against `gitrepo.withRemoteRefs`: unclear. Every fetch and push takes that lock inside `internal/gitrepo`, not in the engine. Only the origin judge's direct `HoldRemoteRefs` at `originreconcile.go:535` is an engine-side acquisition.
- **D7, lock-wait hook** against `lockWaitHook` in `merge.go`: survives for engine-side acquisitions.
- **D4, `ResetHard` only from `destroy.go`** against `cmd/lym/destructiveguard_test.go`'s banned tokens: survives, with the bound left to D4's Review criterion.

**Findings**

1. MEDIUM, design. Location: `_lym/discussion/decision-record.md:76` (D2's status bullet), with `:45-48` (D1's pull cap).
   - Summary: D3 keeps the destruction gate's dirtiness check "as today". That check runs its own `git status --porcelain` before every gated reset. So pull's code-side reset spawns a second status on that side in that phase, which D2's one-status bound and D1's 10-process pull list both leave out. The record says nothing about the probe.
   - Evidence: `internal/fabricengine/destroy.go:2187-2190` (`resetHardTo` calls `checkPathRequest`); `destroy.go:930-940` (`checkPathDirtiness` → `worktreeDirty`); `internal/fabricengine/dirtiness.go:44-55` (`git status --porcelain`); `destroy.go:2661-2670` (`Fabric.ResetHard` declares `dirtyScopeTracked`).
   - Fix: state in D2 that the gate's live probe is separate from the snapshot status and outside its bound. Then count the probe in D1's pull list, or explain how the cap holds without it.
2. LOW, design. Location: `_lym/discussion/decision-record.md:67-69` (D2's config bullet) and `:48` (D1).
   - Summary: Moving the remote URL read in-process changes the value `reconcileWarpBinding` compares. Today it runs `git remote get-url origin`, which applies `url.<base>.insteadOf` from global config, while a go-git local read returns the raw URL. The record pins go-git's config layers but not this.
   - Evidence: `internal/fabricengine/reconcile.go:252-266`. Observed on git 2.53.0 in a throwaway repo with `GIT_CONFIG_GLOBAL` setting `url."ssh://rewritten/".insteadOf=https://example.invalid/`: `remote get-url origin` printed `ssh://rewritten/a.git`, and `config --get remote.origin.url` printed `https://example.invalid/a.git`.
   - Fix: either keep `get-url` as a git typed read where the rewritten URL is compared, or state that the warp-binding comparison reads the raw URL and that this change is intended.
3. LOW, design. Location: `_lym/discussion/decision-record.md:184-185` (D7's lock bullet).
   - Summary: D7 extends `AwaitLockWaitForTest` to "`internal/gitrepo`'s remote-refs lock". But every fetch and push takes that lock inside `gitrepo.withRemoteRefs`, out of reach of the engine's `lockWaitHook`. The record names neither the verb this test drives nor where the hook fires. A hook placed in `gitrepo` would need a production setter that only fabricengine tests call, against PATTERN-test-only-code.
   - Evidence: `internal/gitrepo/remoterefslock.go:29-55` (`HoldRemoteRefs`, `withRemoteRefs`); `internal/fabricengine/merge.go:30-40` (`lockWaitHook` is engine-private); `internal/fabricengine/export_test.go:1082-1097`.
   - Fix: name the verb and state that the engine fires the hook with the remote-refs lock path before it calls the `gitrepo` method that takes the lock. The origin judge's engine-side hold at `originreconcile.go:535` is one such site.

Throwaway repository created and removed: `.scratch/gitcheck-existing-paths`, along with its scratch config file `.scratch/gitcheck-existing-paths-global.cfg`.

Tool calls:
1. grep for the warp-binding writer and readers and for insteadOf handling: my context lacked who writes and reads `.lym-warp` and whether gitrepo handles insteadOf.
2. Read `codebinding.go:40-64`: to see the other in-process remote URL readers, `HubRepoURL` and `HubOriginURL`.
3. Throwaway-repo experiment: to pin how `remote get-url` and `config --get` treat a global insteadOf on git 2.53.0.
4. Removal of the throwaway repo plus a grep of `resolvePathOwnership`: cleanup, and to see whether the gate's ownership check runs git.
