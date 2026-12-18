```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff I traced what calls it, reads it or describes it, and checked whether the diff leaves any of those wrong.

**Per change, the set found and whether it is covered**

- **`gitexec.RemoteURL` is new and can start git** (`internal/gitexec/remoteurl.go:34-53`): its fallback `runUnconfined(... "remote","get-url" ...)` starts a process.
  - Callers:
    - `gitexec.configuredURL` (`internal/gitexec/hostgate.go:143`): covered.
    - `gitrepo.(*Repo).resolvePushDestination` (`internal/gitrepo/pushdestination.go:90`): **not covered**, see F1.
  - Guard: `cmd/lym/gitrepoboundary_test.go:236-237`, `gitexecEntryPoints`, "names the internal/gitexec functions that spawn git". It still lists only Run, RunGit, RunStdin, RunWithEnv and RunWithin. **Not covered**, see F1.
  - Rule documents:
    - The rule line and the client-boundary bullets of `pattern/PATTERN-gitrepo-client-boundary.md` (lines 25 and 31-40): **not covered**, see F1.
    - The freeze-exceptions paragraph of the same file: updated, covered.
  - Docs: the `internal/gitexec/doc.go` "Repository config", "Config read" and tenter paragraphs and the `gitexec.go:276-277` comment are updated. Covered.
  - Comment: `hostgate.go:141-142` still says "git applies the remote's pushurl and its insteadOf rewrites". Stale wording, see F2.
- **The pinned list entry `resolvePushDestination` is removed** (`cmd/lym/gitrepoboundary_test.go`): forced by the method no longer calling a runner. The spawn it used to make is now hidden from the guard, see F1.
- **`configEntry` became `dotgit.ConfigEntry`, and `parseConfigList` gained an origin-to-File mapping**:
  - Callers: `repositoryOverrides`, `configFiles`, `listConfig` and `export_test.go`'s `RepositoryOverridesForTest` all compile against the new fields. Covered.
- **`overrideStore` / `repoOverrides` renamed to `configStore` / `repoConfigs`**:
  - The one caller, `confine.go:118`, is updated, and no test names the old names. Covered.
- **`readRepositoryConfig` rewritten over `readConfigFile`**:
  - Callers `dotgit.go:44` and `worktrees.go:58` keep the same signature. Covered.
- **New `dotgit` exports** (`ListConfig`, `ErrConfigUnsupported`, `ConfigEntry`, `ConfigSources`, `SplitConfigKey`, `ParseConfigBool`):
  - The package doc, `pattern/PATTERN-leaf-packages.md:143` and the `docs/overview.md` dotgit row are all updated.
  - Imports stay stdlib-only (`syscall` and `sync` included), which the leaf test enforces. Covered.
- **`configEnvPrefixes` gains GIT_COMMON_DIR, GIT_CEILING_DIRECTORIES, GIT_DISCOVERY_ACROSS_FILESYSTEM and GIT_OBJECT_DIRECTORY**:
  - Its one reader is `configStoreKey`. Covered.
- **`gitkit.GitWithEnv` is new**:
  - It is a test-support package (PATTERN-test-only-code). Its callers are the two new parity tests. Covered.
- **Research study `test-git-call-sources`**: the preamble outcome and the README index entry are both updated, as PATTERN-research-preamble asks. Covered.
- **Package cost baseline for `internal/dotgit`** (the change description says it was raised): baselines are kept by the hub, not in this repository (`pattern/PATTERN-test-speed.md:343`), so the diff has nothing to show. No finding.

**Findings**

- **F1 — BLOCKING, design, `internal/gitrepo/pushdestination.go:90`**
  - Summary: `resolvePushDestination` now starts git, `git remote get-url --push` through `gitexec.RemoteURL`'s fallback. That call does not go through `runChecked` or one of its kin, carries no `//gitexec:raw` marker, and is no longer pinned.
  - Rule broken: PATTERN-gitrepo-client-boundary, "Running git: `gitexec.Run`, or `runChecked` and its kin in `internal/gitrepo`, raw only at pinned `//gitexec:raw` sites", at `pattern/PATTERN-gitrepo-client-boundary.md:25`. Lines 31-40 of the same file also say a method that runs git for a config read is pinned in `cmd/lym/gitrepoboundary_test.go`.
  - Why the guard misses it: `cmd/lym/gitrepoboundary_test.go:236-237`, `gitexecEntryPoints`, does not list `RemoteURL`. Commit 43e06b9 then removed `resolvePushDestination` from the pinned list.
  - The fallback git used to run through `r.runChecked`, which is confined and frozen. It now runs through `runUnconfined`.
  - No `Pattern-Departure:` trailer on any commit in the range, and no declared PATTERN change, covers this.
  - Evidence: `pushdestination.go:90`, `remoteurl.go:46-53`, `gitrepoboundary_test.go:236-237`, `PATTERN-gitrepo-client-boundary.md:25` and `:31-40`.
  - Fix: add `RemoteURL` to `gitexecEntryPoints`. Then either:
    - split the in-process read into its own gitexec function that never spawns, and have `gitrepo` fall back with `r.runChecked("remote", "get-url", "--push", ...)` and put `resolvePushDestination` back on the pinned list; or
    - amend the PATTERN entry to admit the gitexec read helper.
- **F2 — NIT, consistency, `internal/gitexec/hostgate.go:141-142`**
  - Summary: the doc of `configuredURL` says "git applies the remote's pushurl and its insteadOf rewrites", but the URL is now read in process by `RemoteURL`, and git answers only in its fallback cases.
  - Evidence: the hostgate.go hunk in `006-internal-gitexec.diff`.
  - Fix: say the URL is the one `git remote get-url` prints, with pushurl and the insteadOf and pushInsteadOf rewrites applied.

**Tool calls**

1. Read the tail of `gitrepoboundary_test.go` and grepped `freeze.go` and `gitexec.go`: the context held only the top of the guard file, not its counter or the freeze exception lists.
2. Read `countGitexecCalls`: to see which gitexec callees the guard counts.
3. Read `gitexecEntryPoints` and grepped docs and patterns for stale mentions of `config --list` and `remote get-url`: the entry-point list and the doc references were not in context.
4. Grepped the `docs/overview.md` gitexec and gitkit rows, the baseline files and the `//gitexec:raw` sites: to check the overview and the raw-marker pins.
5. Grepped where baselines live (PATTERN-test-speed) and for hostgate and push-destination tests: to check the baseline claim and the test fixtures that assert the changed behaviour.

No throwaway repository was created.
