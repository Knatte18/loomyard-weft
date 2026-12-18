```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the Goal points of the board entry.

**Decisions.** The decision record has a Goal only and no `Added after Discussion` entries.
- **G1:** the production git layer reads a remote's URL in process.
- **G2:** the production git layer reads a repository's config in process, through go-git or `internal/dotgit`.
- **G3:** a config read is kept across the worktrees of one repository for the life of one call, where that is safe.
- **G4:** every config write and every network call stays with git.
- **G5:** a read in process gives the same answer git does, including `include`, `includeIf` and the worktree's own config.
- **G6 (Measure):** the result is stated in git calls and processes from `package_costs`, never in wall seconds.

**Changes and what each traces to**
- **C1:** `internal/dotgit/config.go`, `configparse.go` and `wildmatch.go`: `ListConfig`, the parser and wildmatch. Traces to G2 and G5.
- **C2:** `internal/dotgit/configparse.go` `configFileParses`, a process-wide per-file parse cache checked by stat. Traces to G3, but goes beyond it (finding 1).
- **C3:** `internal/dotgit/worktrees.go` `readRepositoryConfig` now goes through the new parser, and `stripConfigComment`/`configBool` are removed. No goal point asks for this. Read as a dedup forced by C1, though it changes behaviour (finding 2).
- **C4:** `internal/gitexec/repoconfig.go`: `readConfig`, `configSources`, `systemConfigFile`, `unfollowedConfigEnv`, `configStore`/`configFor`, the wider `configEnvPrefixes`, and `runUnconfined`. Traces to G2, G3 and G5 (falls back to git where the read could differ).
- **C5:** `internal/gitexec/remoteurl.go` `RemoteURL`. Traces to G1 and G5.
- **C6:** `internal/gitexec/hostgate.go` `configuredURL` and `internal/gitrepo/pushdestination.go` now use `RemoteURL`. Traces to G1.
- **C7:** `internal/gitexec/confine.go` switches to the `dotgit.ConfigEntry` type and `repoConfigs`. Forced by C4.
- **C8:** `cmd/lym/gitrepoboundary_test.go` drops `resolvePushDestination` from the pinned list. Forced by C6, since that method no longer calls a runner.
- **C9:** `internal/gitkit` `GitWithEnv`. Test support forced by C10.
- **C10:** `config_git_test.go` and `remoteurl_test.go`, the parity tests against git. Trace to G5.
- **C11:** the doc edits: `dotgit/doc.go`, `gitexec/doc.go`, the `gitexec.go` comment, `docs/overview.md`, and the `PATTERN-gitrepo-client-boundary` and `PATTERN-leaf-packages` backgrounds. Forced by C1, C4 and C5.
- **C12:** `docs/research/README.md` and the `test-git-call-sources.md` preamble outcome. Forced by `PATTERN-research-preamble`, since the change acts on that study.
- **C13:** the Result table in `_lym/landing/summary.md` (not in the diff). Traces to G6, stated in processes and git calls with no wall seconds.

**Decisions and the changes that build them**
- G1: C5, C6.
- G2: C1, C4.
- G3: C2 and C4, but with a wider lifetime than asked (finding 1).
- G4: no change moves a write or network call off git. The only new git call is `git var`, a read. Config writes in `setup.go`, `refwrites.go` and `pushdestination.go` stay on `runChecked`, and `ls-remote` stays with git. Built.
- G5: C1, C4, C5 and C10.
- G6: C13.

**Judged and not raised:** `refscan.go:222/243` (`config --get`, `--get-regexp`) and `treestream.go:150` (`core.excludesFile`) still read config through git. The Goal's `## Seen` frames the target as the `git config --list` and `git remote get-url` lookups started before the call being asked for. These reads are the asked calls themselves, so they are no scope gap.

**Findings**

1. **MEDIUM, class `scope`.** `internal/dotgit/configparse.go:318-357` (`configFileParses`, `readConfigFile`).
   - **Summary:** the cross-worktree keep is process-wide and outlives a call. Goal point G3 asks for a keep "for the life of one call where that is safe".
   - **Evidence:** `configparse.go:318-322` holds a global map. `readConfigFile:337-341` reuses a parse while the file's identity, size and mtime match. The summary's "Design decisions" says it is "safe across worktrees and across calls".
   - **Bound:** `gitexec/doc.go` admits that a file rewritten in place within one clock tick at its old size keeps the stale parse. That risk exists only because the keep lives beyond one call.
   - **No excuse in the range:** no `Pattern-Departure:` trailer or ruling covers the widening.
   - **Fix:** either bound the shared parse to one call, or take the cross-call keep to the run's parent for a ruling that accepts it.

2. **LOW, class `scope`.** `internal/dotgit/worktrees.go:342-368` (`readRepositoryConfig`).
   - **Summary:** routing `readRepositoryConfig` through the strict parser changes what `ListWorktrees` and `dotgit.Read` (`dotgit.go:44`) do. Neither the Goal nor a forced edit asks for that.
   - **What changed:** they now fail on any config line `parseConfig` refuses. That includes the new "whitespace other than a space" refusal (`configparse.go:229-231`, `errConfigWhitespace`). It also includes a non-boolean `core.bare` or `core.ignorecase` (`worktrees.go:366-367`). The old reader tolerated these and read them as false.
   - **Consequence:** a repository whose config git itself accepts, such as one with a tab inside an unquoted value, now makes `ListWorktrees` and `Read` return an error, where before they answered.
   - **Fix:** keep `readRepositoryConfig` tolerant where git accepts the file. For example, treat `errConfigWhitespace` as non-fatal here. Or record why the stricter read is wanted.

No throwaway repositories were created.

Tool calls:
1. Grepped `internal/gitrepo` and `internal/gitexec` production code for the remaining `config` and `ls-remote` git calls. My context held only the `get-url` and `config --list` greps, not the other config reads, and I needed them to judge G2 and G4.
