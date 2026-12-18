---
verdict: BLOCKING
findings:
  - id: F1
    carries: F1
    severity: BLOCKING
    class: design
    location: internal/gitexec/remoteurl.go#ConfiguredRemoteURL
    summary: "ConfiguredRemoteURL, which gitrepo's resolvePushDestination (internal/gitrepo/pushdestination.go:94) calls outside its runners, still starts git: repoConfigs.configFor runs readConfig, which spawns `git config --list` through listConfig/runUnconfined whenever dotgit.ListConfig or configSources fails, and configSources spawns `git var GIT_CONFIG_SYSTEM` through systemConfigFile on a process's first read; its doc and gitexec/doc.go say it starts no git"
    fix: "In internal/gitexec/repoconfig.go split readConfig so the in-process half never spawns: add `readConfigInProcess(gitDir, cwd string) ([]dotgit.ConfigEntry, []string, error)` that runs configSources and dotgit.ListConfig only, and have readConfig call it and fall back to listConfig as now. Give configFor a parameter `gitAllowed bool`; with it unset, configFor returns a kept entry that is current as today, but on a miss it reads through readConfigInProcess and returns its error instead of falling back to git (store the result in s.kept as today when it succeeds). overridesFor passes true. Make configSources take the same flag: with git not allowed and neither GIT_CONFIG_SYSTEM nor a true GIT_CONFIG_NOSYSTEM set, it uses the system file only if a previous call already resolved it, else fails; replace the sync.OnceValues systemConfigFile with a small mutex-guarded holder (resolved bool, path string, err error) whose read-without-spawning accessor configSources uses when git is not allowed. In internal/gitexec/remoteurl.go ConfiguredRemoteURL calls `repoConfigs.configFor(gitDir, cwd, false)` and keeps wrapping any error with ErrRemoteURLNeedsGit; RemoteURL is unchanged, so hostgate's configuredURL still falls back to git. resolvePushDestination needs no change: on ErrRemoteURLNeedsGit it already runs `remote get-url --push` through r.runChecked. Keep ConfiguredRemoteURL's doc line \"It reads the config in process and starts no git\" and gitexec/doc.go's description of it, which then hold."
  - id: F3
    carries: F3
    severity: MEDIUM
    class: design
    location: internal/dotgit/configparse.go#configFileParses
    summary: "The parse cache is still the process-wide configFileParses map, outliving every call; the parent's ruling of 2026-12-18 on F3 asks for a per-call cache passed into ListConfig and readRepositoryConfig, and even the earlier arbiter ruling's doc bound on ListWorktrees or readRepositoryConfig was not added"
    fix: "Carry out the parent's ruling on F3, quoted: \"bound the parse cache to one call: pass a per-call cache into ListConfig and readRepositoryConfig instead of the package-level configFileParses map, as the board entry asks\". The arbiter's earlier F3 ruling (keep the process-wide cache and add a one-tick bound to ListWorktrees' doc) conflicts with it; the code does neither, and this fix follows the parent's later ruling. In internal/dotgit/configparse.go delete configFileParses and parsedConfigFile; add `type configParseCache map[string]configFileParse` and make readConfigFile `func readConfigFile(path string, cache configParseCache) (configFileParse, bool, error)` that returns cache[path] when present and otherwise reads, parses and stores it (no stat stamp needed within one call; drop the sync import if unused). In internal/dotgit/config.go give configReader a `parses configParseCache` field; ListConfig makes one `configParseCache{}` and passes it to both configReader values (the protected one and the main one) and to readRepositoryFormat, which gains a cache parameter; readFile calls readConfigFile(path, r.parses). In internal/dotgit/worktrees.go readRepositoryConfig calls readConfigFile(path, configParseCache{}). Rewrite the docs that promise a cross-call keep: configparse.go's file header (\"and keeps each file's parse while the file stands\"), readConfigFile's doc, ListConfig's doc lines \"A file's parse is kept while the file stands unchanged. So the files the worktrees of one repository share are parsed once.\", and gitexec/doc.go's line \"A config file the worktrees of one repository share is parsed once for all of them.\", each to say a file's parse is kept for one call. In _lym/landing/summary.md remove the What-changes lines on the parse kept while the file keeps its identity, size and modification time, and rewrite the Design-decisions bullet \"The cross-worktree keep is a per-file parse cache...\" to say the parse is kept for one call, while gitexec keeps each directory's config across calls under its file stamps."
  - id: F4
    carries: F4
    severity: MEDIUM
    class: consistency
    location: "_lym/landing/summary.md#Result"
    summary: "The Result section still says only that before is each package's recorded baseline; it does not say other landings may have moved those baselines, and it states the cut of 11,325 processes against the 10,807 lookups the study counted without explaining why the cut is larger, as both F4 rulings require"
    fix: "In _lym/landing/summary.md, section Result, replace the line \"Before is each package's recorded baseline; after is a run of this branch's production code.\" with two sentences: the before figures are each package's recorded cost baseline, which other landings may have moved since it was recorded, and not a run of the merge-base code; after is a run of this branch's code. Replace the line \"That is 11,325 fewer processes, 20.8 percent, against the 10,807 lookups the study counted.\" with: that is 11,325 fewer processes, 20.8 percent, which exceeds the 10,807 lookups the study counted; the run cannot show the cause, and drift in the recorded baselines since the study is the possible cause. This follows the parent's ruling on F4, quoted: \"keep the baselines as the before figures; the Result section says they are baselines other landings may have moved, which is why the cut exceeds the lookups the study counted\", and the arbiter's matching ruling, which asks for baseline drift to be named as the possible cause when the run cannot show it."
prior:
  - id: F1
    status: open
    answer: "The split was made and resolvePushDestination is pinned again in cmd/lym/gitrepoboundary_test.go, but ConfiguredRemoteURL still reaches readConfig's git fallback and systemConfigFile's `git var`, so the in-process half the fix asked for still spawns; carried as F1."
  - id: F2
    status: resolved
    answer: "parseConfig now flags a tab between words and a NUL byte with readsApart instead of failing; readFile and readRepositoryFormat refuse such a file with ErrConfigUnsupported, readRepositoryConfig ignores the flag, and TestListWorktrees has the tab row the fix asked for."
  - id: F3
    status: open
    answer: "configFileParses is still package-level, so the parent's per-call ruling is unmet, and the arbiter's doc bound is absent from ListWorktrees and readRepositoryConfig too; carried as F3 with class design, since the parent ruled it in scope."
  - id: F4
    status: open
    answer: "The Result section names the baselines but neither says other landings may have moved them nor explains the excess over the 10,807 lookups; carried as F4 with class consistency, since the parent ruled it in scope."
  - id: F5
    status: resolved
    answer: "remoteURLFromConfig now returns ErrRemoteURLNeedsGit for a name no local or worktree entry configures and for a remote with no URL, so RemoteURL asks git, which reads .git/remotes and .git/branches only for a remote with no configured URL, as git's remote_get does; RemoteURL's doc now says git answers an unconfigured name."
  - id: F6
    status: resolved
    answer: "The Merge danger section now reads `**Blast radius:** git`, one word covering gitexec's overrides and host gate, dotgit's worktree listing and ProgramPaths, and gitrepo's push URL."
---

### [BLOCKING] ConfiguredRemoteURL still starts git outside gitrepo's runners

**Location:** internal/gitexec/remoteurl.go#ConfiguredRemoteURL, called from internal/gitrepo/pushdestination.go:94

**Issue:** `PATTERN-gitrepo-client-boundary` requires gitrepo to start git only through `runChecked` and its kin, or at a pinned `//gitexec:raw` site.
The round-1 fix split `RemoteURL` and documented `ConfiguredRemoteURL` as the half that "reads the config in process and starts no git".
The code says otherwise. `ConfiguredRemoteURL` calls `repoConfigs.configFor`, and on a cache miss that calls `readConfig`.
`readConfig` falls back to `listConfig`, a `git config --list` run through `runUnconfined`, whenever `configSources` or `dotgit.ListConfig` fails.
That covers `GIT_CONFIG_COUNT` set, a hasconfig include, a tab between words, an empty home and every other `ErrConfigUnsupported` cause.
On a process's first read, `configSources` also spawns `git var GIT_CONFIG_SYSTEM` through `systemConfigFile`.
So a gitrepo push can start git from `resolvePushDestination` outside every runner.
`TestGitrepoBoundary_PinnedRunCallSites` cannot see this, because it counts only the `Run`, `RunGit`, `RunStdin`, `RunWithEnv` and `RunWithin` entry points.
The boundary test itself is intact: `resolvePushDestination` is pinned again, since the push destination still calls `r.runChecked` on its fallback.

### [MEDIUM] The config parse cache is still process-wide

**Location:** internal/dotgit/configparse.go#configFileParses

**Issue:** The record holds two rulings on F3.
The arbiter kept the process-wide cache and asked for a one-tick bound in the doc of `ListWorktrees` or `readRepositoryConfig`.
The parent later ruled for a per-call cache passed into `ListConfig` and `readRepositoryConfig`.
The diff does neither: `configFileParses` is still a package-level map keyed by path and guarded by the stat stamp, and no doc in `internal/dotgit` states the one-tick bound.
The change description's What-changes and Design-decisions sections still present the cross-call keep as the design.

### [MEDIUM] The Result section omits what both F4 rulings ask for

**Location:** _lym/landing/summary.md#Result

**Issue:** The section says that before is each package's recorded baseline.
It does not say that other landings may have moved those baselines.
It also puts the 11,325-process cut beside the 10,807 lookups the study counted without explaining why the cut is larger.
Both rulings on F4 ask for those two statements.

## Focus verdicts

- Push destination and `RemoteURL` against the client boundary: a gitrepo path still starts git outside its runners. The process is `ConfiguredRemoteURL`'s fallback, a `git config --list`, or its first-read `git var`. This is carried as F1. `cmd/lym/gitrepoboundary_test.go` still pins `resolvePushDestination` and every other runner-calling method, but its gitexec-call count does not see `ConfiguredRemoteURL`.
- `readRepositoryConfig` and the parser: a tab between words, or a NUL byte inside a value, now sets `readsApart` instead of failing the parse. `ListWorktrees` and `ProgramPaths` therefore answer for both, and `ListConfig` leaves either file to git. A NUL outside a value still fails the parse, which matches git, since git refuses such a byte where a key or section must start. The tab is covered on both sides: a `TestListWorktrees` row and a `TestListConfig_MatchesGit` row. No test has a NUL row. That gap is below the incremental round's BLOCKING-only bar for new findings, so it is noted here and not raised.
- Legacy remote files: an unconfigured name, or a remote with no URL, now goes to git. git reads `.git/remotes/<name>` and `.git/branches/<name>` only in those two cases, so git's answer stands. `RemoteURL`'s doc matches this behaviour. `ConfiguredRemoteURL`'s "starts no git" does not, which is F1.
- Result and Merge danger: the before figures and the excess over the study's count are F4. The blast radius `git` covers every package whose behaviour the diff changes: `dotgit`, `gitexec` with its host gate, and `gitrepo`. The `two-way` door holds, because the diff changes no record format, config meaning or pushed state.
