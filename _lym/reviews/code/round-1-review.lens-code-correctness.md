```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I walked each function and branch the diff adds or changes through a concrete input.

**Functions and branches, the case I ran, and the verdict**

- `BuildStamp`:
  - Revision `""` gives `""`, so there is no key and the build runs. Correct.
  - `"abc", true` gives `"abc modified=true"`. Correct.
- `LymBuild.sourceKey`:
  - Empty `StoreDir` or empty `Stamp` gives `""`. Correct.
  - When `go env` fails (the stand-in prints nothing and `json.Unmarshal` errors), it logs and returns `""`, and the build runs. Correct.
  - With `spawnTier` set, the log leaves out the cause. Correct.
- `lymSourceKey`:
  - Unchanged tree: same `go env` without `GOGCCFLAGS`, same listing, same file hashes, so same key. Correct.
  - A listed file deleted between `go list` and the hash: `os.Open` errors, there is no key, and the build runs. Correct.
  - A file edited after the key is hashed but before `go build` reads it: the key comes from content A and the binary from content B. **Wrong** (finding 1).
  - Farm call (build root is `<random run dir>/tree`): `go env -json` holds `GOMOD=<random run dir>/tree/go.mod`, so the key is new on every run. **Never reuses** (finding 2).
- `goOutput`:
  - Exit 0 returns stdout. Correct.
  - Non-zero exit returns an error with stderr. Correct.
  - A cancelled ctx kills the group and returns an error, so there is no key, and the build then fails on the same cancelled ctx as before. Correct.
  - `ErrWaitDelay` is treated as success. A truncated listing then fails to decode, so there is no key. Correct.
- `hashFile`: an open error is returned. Correct.
- `prebuildLym`:
  - Key `""` builds as before. Correct.
  - Key hit returns the stored path and a no-op cleanup. Correct.
  - Key miss builds, stores, and then indexes. A failed `indexSource` is logged and the binary is still returned. Correct.
  - `StoreDir` empty: there is no key and the build directory path is returned. Correct.
- `storedBySource`:
  - Missing index, or a missing store directory: false. Correct.
  - Content `"../lym-x"` fails the `Base` check, so false. Correct.
  - The indexed binary was pruned: `refreshStored` returns false, so false. Correct.
  - A failed refresh of the index entry is logged and the result is still true. Correct.
- `indexSource`:
  - A failed write or rename removes the staging file and returns the error. Correct.
  - Prune ordering: `storePrebuilt` prunes before `indexSource` writes, so the new entry is not pruned. Correct.
- `readStartTree`:
  - HEAD read fails: false is logged, so there is no green record and no stamp. Correct.
  - `frontTree` with `Tree` `""` (the front could not read the tree) does not match HEAD, so it falls back to `git status`. Correct.
  - `frontTree` matches HEAD: the call takes the front's `Dirty`. That is correct only while the worktree is unchanged since the front read it (finding 3).
  - `DirtyPaths` fails: false. Correct.
- `startTree.lymStamp`: dirty paths give `modified=true`, the same as the Go toolchain's porcelain-status judgement. Correct.
- `run.go`:
  - A plain root skips both reads, so there is no stamp. Correct.
  - A checkout root skips the stamp. Correct.
  - A failed read leaves `green` nil and the stamp empty, so every prebuild builds. Correct.
- `openGreen`:
  - Dirty start returns nil. Correct.
  - Clean start: tree and commit come from `start`. Correct.
  - A `nil` dirty slice counts as clean. Correct.
- `stillOnTree`:
  - HEAD read error: false, so no pass is recorded. Correct.
  - Same tree: true. A tracked edit made during the run is not seen; this is the documented bound.
- `frontTreeFrom` / `withFrontTree`:
  - No value in ctx: nil. Correct.
  - Value present: a pointer to a copy. Correct.
- `detachRun.runRequest`:
  - `tree.json` missing or undecodable: no identity, so `git status` runs. Correct.
  - `card-verify` gets no identity. Correct.
  - Fixer re-run: `rewriteTreeIdentity` is written before the re-run reads it. Correct.
  - If that write fails, the re-run takes the pre-fixer identity (finding 3).
- `RunAttempt` / farm `runRequest`:
  - `Stamp` is passed through, and `BuildEnv` with `Final` applied is the environment the key's `go` runs see. Correct.
  - The key never repeats on the farm (finding 2).
- `lymBuild` (gatecli): maps the request fields. Correct.

**Findings**

1. MEDIUM · design · `internal/gaterun/prebuild.go:81-125` (the `sourceKey` before the build, `indexSource` after it); `internal/gaterun/sourcekey.go:939-998`
   - Summary: the source key is hashed from the file contents before `go build` reads them, and the resulting binary is indexed under that key unchecked. A compiled or embedded file edited while the build runs leaves a binary of the new content indexed under the old content's key. A later call on the old content gets that stale binary without a build, for as long as calls keep refreshing the entry, and its tests can pass or fail against code that is not the tree's.
   - Evidence: `prebuildLym` computes `sourceKey := build.sourceKey(ctx, spawnTier)` before `exec.CommandContext(... "build" ...)`, and after the build calls `indexSource(build.StoreDir, sourceKey, filepath.Base(stored))` with no re-check.
   - Fix: compute the key again after the build and index only when it is unchanged.

2. MEDIUM · design · `internal/farmserve/runner.go:208` (`attempt.Stamp = gaterun.BuildStamp(...)`); `internal/gaterun/sourcekey.go:949-963`
   - Summary: on the farm the source key can never repeat. The key hashes all of `go env -json`, whose `GOMOD` is `<build root>/go.mod`. The farm's build root is `opts.RunDir/<tree>`, and `ramRoot.newRun` gives each run a fresh random directory. So the farm stamp reuses nothing: it only adds a `go env` run, a `go list -deps` run and the hashing of every file to each farm prebuild. The change description says the farm stamp turns the index on, which the code does not bear out.
   - Evidence:
     - `internal/farmserve/ramroot.go:137-154`: random run directory name.
     - `internal/farmserve/runner.go:134` (`tree := filepath.Join(opts.RunDir, lymdirs.FarmRunTreeName)`) and `:205` (`attempt.BuildRoot = tree`).
     - `go env -json` here prints `"GOMOD": ".../go.mod"`.
   - Fix: drop root-dependent entries (`GOMOD`, and `GOWORK` when set to a path inside the root) from the hashed env, or rebase them on the root, so equal trees at different paths key alike.

3. LOW · design · `internal/gatecli/starttree.go:32-33`; `internal/gatecli/detachfixer.go:252,329-336`
   - Summary: the runner trusts the front's `Dirty` whenever HEAD's tree still matches, though the worktree may have changed since the front read it. If an uncommitted tracked edit lands in that gap, a front that saw a clean tree opens the green record as clean, and a pass is recorded for HEAD's tree over different tested content. The same happens on the cold-fixer re-run when `rewriteTreeIdentity`'s write fails (it is only logged) and the fixer left its edits uncommitted on an unchanged HEAD: the re-run takes the pre-fixer clean identity. The doc bound speaks only of an edit "after the call starts".
   - Evidence: `readStartTree` returns `frontTree.Dirty` with no check of the worktree; `rewriteTreeIdentity` logs a failed write and the re-run reads `tree.json` again (`detachrun.go:402`).
   - Fix: fail the re-run's identity on a failed rewrite (remove `tree.json`, so the runner reads `git status`), and let the bound in `gatecli`'s doc name the gap from the front's read onward.

Tool calls:
1. Read `RunAtLowPriority` (`internal/gaterun/child.go`) and `RunAttempt`'s build-env setup (`internal/gaterun/attempt.go:85-112`), to check that `goOutput`'s spawn is waited on and which environment the farm key's `go env` sees. My context had only the diff hunk of `attempt.go`.

I created no throwaway repositories.
