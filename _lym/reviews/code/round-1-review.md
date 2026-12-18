---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/gitrepo/pushdestination.go:90
    summary: resolvePushDestination now starts `git remote get-url --push` through gitexec.RemoteURL's fallback, outside gitrepo's runners and unpinned, which PATTERN-gitrepo-client-boundary forbids
    fix: "In internal/gitexec/remoteurl.go, split RemoteURL: add an exported function that only reads in process, such as `ConfiguredRemoteURL(gitDirArgs []string, cwd, name string, push bool) (string, error)`, which never spawns and returns an exported sentinel `ErrRemoteURLNeedsGit` (the renamed errRemoteURLNeedsGit) where git must answer. Keep RemoteURL as that read plus its runUnconfined fallback for hostgate's configuredURL. In internal/gitrepo/pushdestination.go resolvePushDestination, call gitexec.ConfiguredRemoteURL, and on errors.Is(err, gitexec.ErrRemoteURLNeedsGit) fall back to `r.runChecked(\"remote\", \"get-url\", \"--push\", dest.remote)` with strings.TrimSpace, as before the change. Put \"resolvePushDestination\" back into gitrepoPinnedRunBoundMethods in cmd/lym/gitrepoboundary_test.go. Unverified: whether a handle built by gitrepo's runner-wrapping constructor needs the in-process read to see the same HOME and global config as its wrapped git does; I did not read that wrapper."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/dotgit/worktrees.go#readRepositoryConfig
    summary: readRepositoryConfig now fails on a config git accepts, such as a tab inside an unquoted value, so ListWorktrees and ProgramPaths error where they answered before, and fabric's worktree List falls back to git only on ErrRefStorage
    fix: "Make the whitespace refusal a property of the parse, not a parse failure. In internal/dotgit/configparse.go, have value() record a mixed-whitespace value instead of returning errConfigWhitespace: return the value with each such byte kept and set a flag the parse carries (for example a `mixedWhitespace bool` on parsedConfigFile, returned by readConfigFile beside the lines). In config.go readFile, fail with unsupported(...) when that flag is set, so ListConfig still leaves such a file to git. readRepositoryConfig in worktrees.go ignores the flag, since core.bare, core.ignorecase and the extensions it reads are words or booleans. Add a row to an existing worktree-listing test whose config holds `[alias]\\n\\tlg = log\\t--oneline` and wants the listing to succeed. Unverified: whether git accepts a NUL byte in a config file, which parseConfig also refuses; the fixer checks it with git before deciding whether readRepositoryConfig must tolerate it too."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/dotgit/configparse.go#configFileParses
    summary: the per-file parse cache is process-wide and outlives one call, while the board entry asks for a keep across a repository's worktrees for the life of one call where that is safe
    fix: "The run's parent chooses one. Either accept the cross-call keep, which the stat stamp (identity, size, mtime) guards and which gitexec/doc.go already bounds for a file rewritten within one clock tick at its old size; or bound the parse cache to one call by passing a per-call cache into ListConfig and readRepositoryConfig instead of the package-level configFileParses map. The cross-call keep also newly applies that one-tick bound to ListWorktrees' read of core.bare, core.ignorecase and the extensions, which read the file fresh before this change."
  - id: F4
    severity: MEDIUM
    class: decision
    origin: handler
    location: _lym/landing/summary.md#Result
    summary: the Result table's before column is each package's recorded baseline, not a run of the merge-base code, so the claimed cut of 11,325 processes may hold drift from other landings; it already exceeds the 10,807 lookups the study counted
    fix: "Figure needed: the git calls and processes from `lym gate report`'s package_costs for fabricengine, battencli, boardengine, pairteardown, fabriccli, beamcli and landingshed, run at the merge base b9ef024ac6c600b3a9c4b1d3b16606354026fe88, so that before and after come from the same tree but for this change. The fixer cannot take it, since it builds no other commit. The run's parent chooses: accept the baseline as the before figure and have the Result section say the before figures are baselines that other landings may have moved, explaining why the cut exceeds the lookups counted; or have the figure taken at the merge base and the table restated from it."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gitexec/remoteurl.go#remoteURLFromConfig
    summary: a remote defined only by a legacy .git/remotes/<name> or .git/branches/<name> file is refused as not configured, while git remote get-url answers it, and the fallback to git is never reached
    fix: "In remoteURLFromConfig, when no local or worktree entry configures the name, return fmt.Errorf(\"%w: no config entry configures remote %s\", errRemoteURLNeedsGit, name) instead of the plain not-configured error, so RemoteURL asks git, which reads the legacy files and refuses an unconfigured name itself. Rewrite RemoteURL's doc comment line \"It fails, as git does, for a name the repository's own config, or a file it includes, configures no remote of\" to say that git answers a name no config entry configures. The rows AnUnconfiguredNameIsNoRemote and ARemoteOnlyTheGlobalConfigSetsIsNoRemote of TestRemoteURL_MatchesGit still want a refusal, which git's own exit gives."
  - id: F6
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: "the blast radius `gitexec` names less than the diff can break: the change also rewrites dotgit's repository-config read behind ListWorktrees and ProgramPaths, and gitrepo's push destination"
    fix: "In the `## Merge danger` section of _lym/landing/summary.md, change the line to `**Blast radius:** git`, one word that covers gitexec's overrides, dotgit's worktree listing and gitrepo's push URL."
---

The change follows the board entry's Goal well.
The config read follows git closely, defers to git wherever its answer could differ, and every config write and network call stays with git.
The parity tests compare against real git for every row that does not assert a deferral.
Two defects block: F1 breaks the git client boundary rule, and F2 is a regression in dotgit's existing worktree listing.

### [BLOCKING] gitrepo starts git outside its pinned runners

**Location:** internal/gitrepo/pushdestination.go:90

**Issue:** `resolvePushDestination` used to read the push URL with `r.runChecked("remote", "get-url", "--push", ...)`, which made it a pinned runner-calling method.
It now calls `gitexec.RemoteURL`, which falls back to `runUnconfined`, a raw `exec.Command` of git (`remoteurl.go:46-53`, `repoconfig.go` `runUnconfined`).
PATTERN-gitrepo-client-boundary's rule reads: "Running git: `gitexec.Run`, or `runChecked` and its kin in `internal/gitrepo`, raw only at pinned `//gitexec:raw` sites".
Its background also says each method that runs git for a config read "is pinned in `cmd/lym/gitrepoboundary_test.go`".
Commit 43e06b9 removed `resolvePushDestination` from `gitrepoPinnedRunBoundMethods`.
`gitexecEntryPoints` (`gitrepoboundary_test.go:237`) does not list `RemoteURL`, so the guard cannot see this spawn.
No `Pattern-Departure:` trailer covers it.
The fallback also no longer goes through the handle's runner, so a runner-wrapped handle's push-URL fallback now runs on the host.

### [MEDIUM] readRepositoryConfig now refuses configs git accepts

**Location:** internal/dotgit/worktrees.go#readRepositoryConfig

**Issue:** `readRepositoryConfig` now parses with `parseConfig`, which fails with `errConfigWhitespace` for an unquoted value holding a tab between words (`configparse.go:229-231`).
git accepts such a value; the correctness lens confirmed this with git 2.53 on `name = John<TAB>Doe`.
The refusal exists so that `ListConfig` defers to git, but `readRepositoryConfig` has no deferral.
`ListWorktrees` and `Geometry.ProgramPaths` (`dotgit.go:44`) now return an error for such a repository.
`fabricengine/worktreelist.go:26-31` falls back to git only on `ErrRefStorage`, so fabric's worktree `List` fails outright.
The old reader answered for the same file.

### [MEDIUM] The parse cache outlives one call

**Location:** internal/dotgit/configparse.go#configFileParses

**Issue:** the board entry asks to keep "a config read across the worktrees of one repository for the life of one call where that is safe".
`configFileParses` is a package-level map that keeps each file's parse for the life of the process, guarded by the file's identity, size and mtime.
The change description defends this as "safe across worktrees and across calls".
gitexec's existing per-directory store already crossed calls under the same stamp rule, so the widening is defensible.
It is still a departure from the entry's wording that no ruling records, so it goes to the parent.

### [MEDIUM] The before figures are baselines, not a merge-base run

**Location:** _lym/landing/summary.md#Result

**Issue:** the Result section says "Before is each package's recorded baseline; after is a run of this branch's production code."
A baseline is the cost a package had at some earlier landing, lowered whenever a landing beat it (PATTERN-test-speed), so it is not the current code without this change.
The claimed cut of 11,325 processes is larger than the 10,807 lookups the study counted, which the section leaves unexplained.
The figures are in processes and git calls, as the entry asks, and the counts themselves show the changed path ran.

### [LOW] A legacy remotes file is refused where git answers

**Location:** internal/gitexec/remoteurl.go#remoteURLFromConfig

**Issue:** `configured` is set only from local or worktree config entries, and the not-configured error does not wrap `errRemoteURLNeedsGit`, so RemoteURL never asks git.
git reads `.git/remotes/<name>` and `.git/branches/<name>` too; the correctness lens confirmed with git 2.53 that it prints such a remote's URL.
Before the change, both callers asked git and got that URL.

### [LOW] The blast radius is narrower than the diff

**Location:** _lym/landing/summary.md#Merge danger

**Issue:** the section names `gitexec`, but the diff also changes `dotgit`'s repository-config read behind `ListWorktrees` and `ProgramPaths`, which fabric, tenting and shuttleengine call, and `gitrepo`'s push destination.
The `two-way` door holds: the diff changes no record format, no config meaning, deletes nothing and pushes nothing.

## Rejected

- The NIT that the doc of `hostgate.go` `configuredURL` is stale: it says git "applies the remote's pushurl and its insteadOf rewrites", which still describes the URL returned, since RemoteURL reproduces git's rewrites.
- That `docs/research/README.md` and the study's preamble name the task `git-lookups-in-process`: the research index names the task slug of each acting change by convention, as many of its entries do (for example `driver-settles-stops`, `stall-watch-fixes`), so the name is the repository's own subject.
- The scope lens rated the readRepositoryConfig change LOW, as scope. It is kept once, as F2, at the correctness lens's severity, since it is a regression in a production listing that has no fallback.
