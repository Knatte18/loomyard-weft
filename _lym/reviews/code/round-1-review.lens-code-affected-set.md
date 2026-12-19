```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, I traced what calls, reads, asserts or documents it, and checked whether the diff left any of that wrong.

**Per change, the set found and whether it is covered**

- **`CloneQuery.Config`, and `cloneRepo` passing `autoGCOffSettings`**
  - Callers: `cloneflow.go:318`, which clones the hub's stores (`cloneRepo`). The other `Clone` callers, `recordsprobe.go:37` and `resetsubpathcheck.go:33`, pass no `Config` and are unaffected. Covered.
  - `cmd/lym/gitrepoboundary_test.go:123` still pins `Clone` as run-bound. Covered.
  - Rule document `pattern/PATTERN-fabric-boundary.md` "Store housekeeping" (lines 162-164, 170) and the PATTERN.md fabric-boundary summary say only `housekeeping.go` writes the stores' `gc.*` and `maintenance.*` keys, and that `Topology.Add` sets them. **Broken** (F1).
  - Docs on `housekeeping.go:60-67` (`autoGCOffSettings`, `disableStoreAutoGC`) are still accurate. Covered.
- **`landingRunDone` → `landingRunsDone`**
  - Callers: `unsettledOf` and `heldByRefOrLanding`, both updated in the diff. Covered.
  - Error text changed from "for the run %q" to "for the runs %q". No test or doc asserts the old text. Covered.
  - Docs on `UnsettledLandings` and `heldByRefOrLanding` are unchanged and still accurate. Covered.
- **`post-checkout.sh`: the worktree root now comes from `$PWD`**
  - The diff leaves an untouched comment just below the changed line that still says "git answers an absolute path…". **Stale** (F3).
  - `broadflows_test.go:32,74` installs the hook and reads it by path. Covered.
  - PATTERN-cwd-resolution bans `git rev-parse --show-toplevel` outside `lymcwd`; the diff removes a use, so nothing breaks.
- **`gitrepo/doc.go` and `RepairWorktree`'s in-process registration write**
  - The package doc names the write (`doc.go:12-13`). Covered.
  - `pattern/PATTERN-gitrepo-client-boundary.md:9-11` is the background the package doc points to for the split. It still says go-git and dotgit only read, and every mutation goes through the git CLI. **Not updated** (F2).
  - `pattern/PATTERN-fabric-boundary.md:135-150` asks that a write below a git dir made outside the gate name its guard in its doc comment. The new write's doc comment names none. **Not covered** (F4).
  - The only caller is `destroy.go:2133`, whose failure path is unchanged. Covered.
  - `gitrepoboundary_test.go:121` still pins it, since it still calls `runChecked`. Covered.
- **`DropRemoteTracking` skipping absent refs and keys**
  - The only caller is `add.go:533` (`runTrackingDrop`). Covered.
  - `TestDropRemoteTracking` (`pushbranch_integration_test.go:153-182`) checks the result, including a repeat call. Covered.
  - The boundary pin at `gitrepoboundary_test.go:49` still holds. Covered.
  - The remote-refs lock section of PATTERN-gitrepo-client-boundary is unaffected.
- **`HasUnpushed` answering true with no git when there is no upstream**
  - Callers: `pushanchored.go:116,525`, `bolt.go:212`, `pushclassified.go:229`, `recordsgit.go:231`, `push.go:499`, `battencli/catchup.go:401`, `runpusher/targetreads.go:78`, `boardengine/ownerset.go:307`, `boardengine/sync.go:72`, `machinecli/cli.go:123`. The answer is the same as before (true), so all are covered.
  - Doc comment updated. Covered.
- **`FirstParentMessages` returning nothing for a range whose ends meet**
  - Callers: `landing.go:97` (`firstParentLog`), which before got an empty slice and now gets nil. It ranges over the result, so it is unaffected.
  - `gitreads_integration_test.go:243`. Covered.
- **`configEntriesInProcess` now going through `configListingInProcess`**: no outside effect, since the wrapped-handle check was already there. Covered.
- **Commit messages**: neither commit has a `Pattern-Departure:` trailer, and F1 departs from a PATTERN entry without one.
- **Declared PATTERN changes**: the directive declares none, so there is nothing to check.

**Findings**

- **F1 — BLOCKING, design.** `internal/fabricengine/clone.go:390-391`: `cloneRepo` now writes `gc.auto` and `maintenance.auto` into the hub's code and records stores through `git clone --config`. PATTERN-fabric-boundary keeps writing those keys to `housekeeping.go` alone. No `Pattern-Departure:` trailer covers this, and the background still says `Topology.Add` sets them.
  - Evidence: `pattern/PATTERN-fabric-boundary.md:3` and `:163-164` ("Only `internal/fabricengine/housekeeping.go` … writes their `gc.*` and `maintenance.*` keys"), `:170`. Caller: `internal/fabricengine/cloneflow.go:318`.
- **F2 — MEDIUM, consistency.** `internal/gitrepo/worktreewrites.go:264-292` and `internal/gitrepo/doc.go:12-13`: gitrepo now writes a git-dir file in process, but the background that the package doc names for "the enforced split" still describes go-git and dotgit as read-only, with every mutation going through gitexec. The rule document did not land with the change.
  - Evidence: `pattern/PATTERN-gitrepo-client-boundary.md:9-11`, `:7`; `internal/gitrepo/doc.go:14`.
- **F3 — LOW, consistency.** `internal/fabricengine/post-checkout.sh`: the comment just below the changed root line still reads "git answers an absolute path with no trailing slash, so parameter expansion splits it". The value now comes from `$PWD`, not from git.
  - Evidence: `post-checkout.sh`, the lines after `WORKTREE_ROOT="$PWD"`.
- **F4 — LOW, consistency.** `internal/gitrepo/worktreewrites.go:253-269`: the new write below a worktree's git dir runs outside fabric's destruction gate, and the doc comments of `RepairWorktree` and `repairMovedWorktreeInProcess` do not name the guard that stands in for it. Before, git's own repair made the write.
  - Evidence: `pattern/PATTERN-fabric-boundary.md:135-139`; caller `internal/fabricengine/destroy.go:2133`.

I created no throwaway repositories.

Tool calls:
1. Read `cloneRepo` and grepped its callers, to confirm it clones the hub's stores; my context lacked `cloneflow.go`'s call site.
2. Grepped for writers and rules of the `gc.auto` and `maintenance.auto` keys, to find every document that describes who writes them.
3. Grepped docs and patterns for `show-toplevel`, `post-checkout`, `worktree repair` and the "mutates the working tree" wording, to find documents describing the hook and the gitrepo write split.
4. Grepped for the old landing error text and read `hubforge/hub_test.go`'s config table, to find tests that assert the changed message or the config keys.
