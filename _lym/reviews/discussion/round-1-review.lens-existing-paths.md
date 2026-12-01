```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced each state, setting, file or invariant a decision changes through the code that already runs.

**Paths traced, by decision**

- **D1 / D7, builder cap:** `builderbudget_test.go` `builderCallCap` and the counter in `TestEngineTests_StayWithinTheBuilderCallCap`. Survives: the record sets the cap again and removes narrow tests in the same card.
- **D1, git process count:** the `LYM_FIXTURE_GIT` marker and trace2 method in `fabric-core-remeasure-2026-12-01.md`. Survives for fixture exclusion. Splitting the count per verb call is the walkthrough and bound lenses' question, not this one's.
- **D2, `Reread`:** `fabriccore.Answer.Reread` and its users (originjudge, pushside, pairpush, teardownchild, removal, cleanup, prune, takeover, remotewarp, mergeflow, commit). Survives: the field exists and D2's phase rule reads it.
- **D2, in-process ref and worktree reads:** `dotgit` refuses ref storage other than `files` (`ListWorktrees` returns `ErrRefStorage`) and the record keeps the git fallback. Survives.
- **D2, in-process config reads:**
  - `gitrepo` `RemoteURL`, `Upstream`, `UpstreamSHA`, and the `repo.Config()` calls in `refreads.go`, `blobread.go` and `pushdestination.go`. All read local config only.
  - Engine `config --get` reads: `cleanup.go:316`, `recordsreads.go:258`, `recordsgit.go:261`, `pushclassified.go:370`, `recordslayout.go:86`. All read local keys, so they survive.
  - Hooks path, `hook.go:58-66` (`InstallPostCheckoutHook`, which runs `rev-parse --git-path hooks`). **Breaks**, finding 1.
- **D3, ownership tokens:** `createdToken` and `createdBranchToken` in `destroy.go:120-133`, their minters `createExclusiveDir` and `createGitWorktree`, and the `createdToken{` literal ban in `cmd/lym/destructiveguard_test.go`. The bullet "an action carries ownership tokens" cannot hold: `fabriccore` cannot hold an engine-private, guard-protected type. The later bullet, where the token stays in the mutation record, survives. This is an internal contradiction, so it belongs to the interactions lens; noted only.
- **D4, engine files that run git through `gitexec`:** `clone.go`, `pushclassified.go`, `snapshotuncommitted.go` and the others. The exceptions survive for `destroy.go` and `housekeeping.go`. Config writes also run outside those two files: `cloneflow.go:420`, `clone.go:803-806`, `seedlocalbares.go:68`. No `gitrepo` method writes config today. This is enumeration, so per the rubric it is not flagged.
- **D4, guard scans of `internal/gitrepo`:** the pinned list in `cmd/lym/gitrepoboundary_test.go` must equal the run-bound methods exactly, so every new typed read that spawns git must join it. **Breaks** finding 2's acceptance criterion; finding 2.
- **D6 / D7 / D4 / D5, files on allowlists outside fabric:** `scankit` reports stale entries (`scankit.go:259-273`).
  - `cmd/lym/destructiveguard_test.go` lists `doc.go`, `gitexclude.go`, `pendingflags.go`, `recordsprobe.go`, `resetsubpathcheck.go`, `worktreetree.go`, `index.go`, `mergestate.go`, `junction.go` and others.
  - `cmd/lym/cwdmutation_test.go:33` names `internal/fabricengine/coalesce_integration_test.go`.
  - **Breaks** when files are deleted or their audited call goes away; finding 2.
- **D7, deleted engine tests:** `hook_test.go:343-373` pins the hook landing where `core.hooksPath` points, and no D7 list item covers it. Together with D2 it **breaks**; finding 1.
- **D8, message-text assertions outside fabric:** survives as the record states it.
- **D10, the `PATTERN-fabric-core` Tests rule:** `TestFabricTests_ImportNothingAboveFabric` is still stated by `PATTERN-fabric-boundary`. Survives.

**Findings**

1. **MEDIUM — design — `_lym/discussion/decision-record.md`, D2's in-process reads bullet and D1's pull paragraph ("Config, remote URL and hooks path reads run in-process").**
   - Summary: an in-process hooks-path read through go-git misreads `core.hooksPath` when global or system config sets it, or an include does. D7 also deletes the one test that pins the hook landing there. The record is silent on both.
   - Evidence:
     - `InstallPostCheckoutHook` asks git on purpose because composing the path "ignores core.hooksPath" (`internal/fabricengine/hook.go:59-63`).
     - go-git v5.19.1's `Repository.Config()` returns only `r.Storer.Config()`, the repository's `.git/config`. Only `ConfigScoped` loads the global and system layers (`$GOMODCACHE/github.com/go-git/go-git/v5@v5.19.1/repository.go:558-579`), and the existing `gitrepo` reads use `Config()` (`internal/gitrepo/refreads.go:113`, `internal/gitrepo/remote.go:47-57`).
     - The pinning test is `internal/fabricengine/hook_test.go:343-373`, and no D7 list item covers it.
   - Fix: D2 states that the hooks path keeps `git rev-parse --git-path hooks`, or reads every config layer with its include semantics, pinned by a tool fact. D7 or the acceptance criteria keep `core.hooksPath` covered in a broad test.
2. **MEDIUM — consistency — `_lym/discussion/decision-record.md`, the D8/D9 acceptance criterion ("with only assertions on fabric's message text changed").**
   - Summary: the redesign forces changes to `cmd/lym` guard tests that the criterion forbids:
     - `scankit` allowlists fail on stale entries once D4, D5, D6 and D7 delete or rewrite engine files that the destructive-guard and cwd-mutation allowlists name;
     - `gitrepoboundary_test.go`'s pinned method list must grow for each new `gitrepo` read that spawns git.
   - Evidence:
     - `internal/testkit/scankit/scankit.go:259-273` ("stale allowlist entry %q matched nothing; remove it");
     - `cmd/lym/destructiveguard_test.go:87-119`;
     - `cmd/lym/cwdmutation_test.go:33`;
     - `cmd/lym/gitrepoboundary_test.go` (the methods must equal `gitrepoPinnedRunBoundMethods` exactly).
   - Fix: the criterion also allows guard allowlist and pinned-list updates outside fabric that a moved or deleted file forces. A Constraint names `gitrepoboundary_test.go`'s pin as the place every new spawning `gitrepo` read joins.
3. **LOW — design — `_lym/discussion/decision-record.md`, D4's parser-move bullet.**
   - Summary: some engine reads that D4 moves into `internal/gitrepo` remove a throwaway directory with `os.RemoveAll`. These are `WorktreeTreeID`'s index dir and `checkSubpathBeforeReset`'s stage dir. The destructive guard scans only `internal/fabricengine`, so the moved removal leaves the guard's audit and needs no allowlist entry. The record bounds only destructive and `gc` methods.
   - Evidence: the allowlist reasons for `resetsubpathcheck.go` and `worktreetree.go` (`cmd/lym/destructiveguard_test.go:97-99`), and the scan root `internal/fabricengine` (`cmd/lym/destructiveguard_test.go:59-61`).
   - Fix: D4 states that a moved read keeps temp-directory removal under `lymtemp` or in the engine, or accepts that it leaves the guard and names the bound.

No throwaway repositories created.

Tool calls:
- go-git `Repository.Config` and `ConfigScoped` in the module cache: my context had no record of the config scope go-git reads.
- grep of the destructive guard's stale-entry checks and of outside references to engine test files: to learn whether deleting engine files breaks guards outside fabric.
- grep of engine test-file keys in the `cmd/lym` allowlists and of `scankit`'s stale reporting: one hop past that.
- grep of the engine's `"config"` git invocations: to trace config reads and writes against D2 and D4.
- grep of `hooksPath` outside `hook.go`: to find the test that pins the hooks-path behaviour.
