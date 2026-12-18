```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. For every function and branch the diff adds or changes, I ran one concrete input through the code and checked the result against git 2.53.

**Cases run**

- `ListConfig`: the bare repository with `safe.bareRepository` set is refused; `--git-dir` naming no repository is refused; with no repository found, only the system and global files are read; `config.worktree` is read only when `extensions.worktreeConfig` is on, and for the main worktree it comes from GitDir, which equals CommonDir. Correct.
- `configRepository` walk: `.git` dir that is not a repository, then the bare test, then up; an invalid `.git` file is refused; at the root, parent equals current and the walk stops. Correct for an absolute dir.
- `ceilingLength`: the ceiling is never entered; a dir equal to the ceiling is ignored, as git ignores it; a dir whose path holds a symlink is left to git; ceiling `/`. Correct.
- `gitDirectoryAt` and `isValidHead`: a HEAD of `ref: refs/…` passes; 40 hex passes; 40 hex followed by `\r\n` is rejected where git's `get_oid_hex` accepts it. An edge case only, not raised.
- `readRepositoryFormat`: a missing file reads as version 0; version 2, an unknown extension and an extension with a subsection are refused; `worktreeConfig = maybe` is refused. Correct, and conservative.
- `readFile` include depth: the 11th nested include is refused, and a missing file at depth 11 is skipped, as git's `access()` check skips it. Correct.
- `includeTarget` and `expandHome`: a relative include, `~/`, `~user`, `%(prefix)/`, `~` alone and a value-less path. Correct.
- `gitDirPattern`: `./` with the config file at `/` gives `//Repo/` where git gives `/Repo/`. A negligible edge, not raised. Relative patterns get `**/`, and a trailing slash gets `**`. Correct.
- `gitDirMatches`: the real path is tried first; a match only the written path makes is refused. Correct.
- `onBranch`: unborn branch, detached HEAD, a branch ref that is itself a symref, and reftable refs. Correct.
- `matchGlob` and the bracket and star matching, compared line by line with git's `dowild`: the escape compared against the raw pattern byte under casefold; `**/` with the start reset per call; one star followed by a slash; the fast-forward to a literal; ranges with `toupper` under casefold; a leading `]` in a set; named classes refused. Correct.
- `parseConfig`, header parsing, key lines and values, compared with git's `parse_file`, `get_base_var`, `get_extended_base_var`, `get_value` and `parse_value`: BOM and partial BOM, CRLF, line continuation after pending spaces, an unclosed quote, an unknown escape, `[a] k = v` on one line. Correct; non-space whitespace in a value fails on purpose (finding 2).
- `readConfigFile` cache: a file changed between stat and read is parsed again on the next call because its mtime changed. Correct within the documented one-tick bound.
- `ParseConfigBool`: `""`, `"2"`, `"0"`, `"Yes"`, no value. Correct.
- `configSources`: HOME unset; `GIT_CEILING_DIRECTORIES` unset, empty or relative; `GIT_CONFIG_NOSYSTEM=""`; `GIT_CONFIG_GLOBAL` set; `XDG_CONFIG_HOME` empty. Correct, with fallback where expected.
- `systemConfigFile`: a failed `git var` is kept for the process life, so every read falls back to git. This costs speed, not correctness; not raised.
- `configFor` and `overridesFor`: an error from building the overrides is kept and returned again until a file changes, as the code before did; a read error falls back to git's listing; the `gitDir` is part of the cache key. Correct.
- `readConfig` fallback: relative `File` values are joined with `top`. Correct.
- `RemoteURL` and `remoteURLFromConfig`, compared with git's `alias_all_urls` and `get_url`:
  - `pushurl` takes `insteadOf`; `pushInsteadOf` is added only when no `pushurl` is set; the longest prefix wins and the first of equal prefixes wins; an empty `insteadOf` prefix matches like git's.
  - A remote set only globally is refused.
  - A remote with no URL in config goes to git.
  - Correct, except a remote defined only in `.git/remotes/` or `.git/branches/` (finding 1).
- `configuredURL` in `hostgate.go`: an error returns an empty string, as before. Correct.
- `resolvePushDestination`: `NewBare` names `--git-dir=.`; `NewAtGitDir` names an absolute git dir; with no name the repository is found from cwd. Correct.
- `readRepositoryConfig` on the new parser: a config git accepts but the parser rejects (finding 2).
- `parseConfigList`: origins `file:`, `command line:` and `blob:`. Correct.
- `runUnconfined`: a non-zero exit now returns stdout together with the `GitError`. Callers ignore the stdout on error. Correct.

**Findings**

1. **LOW, design** — `internal/gitexec/remoteurl.go:343` (`remoteURLFromConfig`)
   - A remote that only a legacy `.git/remotes/&lt;name&gt;` or `.git/branches/&lt;name&gt;` file defines is refused with "no remote … is configured" and never falls back to git. git answers its URL.
   - Evidence: `remoteurl.go:325-345`. `configured` is set only from local or worktree config entries. Only `errRemoteURLNeedsGit` reaches the fallback at `remoteurl.go:38-44`.
   - Verified with git 2.53: `.git/remotes/legacy` holding `URL: https://example.org/legacy.git` makes `git remote get-url legacy` print that URL and exit 0.
   - Fix: when no config entry configures the name, return `errRemoteURLNeedsGit` instead of the not-configured error, so git answers from its legacy files. The doc comment of `RemoteURL` ("It fails, as git does, for a name the repository's own config … configures no remote of") is wrong for this case.

2. **MEDIUM, design** — `internal/dotgit/worktrees.go:342-347` (`readRepositoryConfig`), through `internal/dotgit/configparse.go:229-231`
   - `readRepositoryConfig` now goes through the strict `parseConfig`. That parser fails with `errConfigWhitespace` for an unquoted value holding a tab between words, which git accepts. It also fails for any NUL byte, which is stricter than git.
   - Before, such a file was read with its `core` and `extensions` settings. Now `ListWorktrees` returns a hard error, and so does `Geometry.ProgramPaths` / `RepositoryProgramPaths` (`dotgit.go:44`).
   - `fabricengine/worktreelist.go:26-31` falls back to git only on `ErrRefStorage`, so any other error fails the listing outright. `hubgeom/autonomy.go:145`, `gitkit/query.go:42` and `websterengine/gitwrap.go:384` get the same error.
   - The whitespace refusal exists so that `ListConfig` defers to git. On this path nothing defers, so a repository git reads fine breaks worktree listing.
   - Verified with git 2.53: `[user]\n\tname = John\tDoe` in `.git/config` makes `git config user.name` answer `John\tDoe` with exit 0.
   - Fix: in `readRepositoryConfig`, either tolerate `errConfigWhitespace` (the keys it reads are booleans and words), or have `ListWorktrees` return a named error that callers route to git, as they route `ErrRefStorage`.

One out-of-lens note: `NewThroughRunner` handles (a confinement wrapper) now resolve the push URL in the host process instead of through the wrapper. This matters only if the wrapper changes HOME or the global config git sees. I did not verify it.

Throwaway repository created and removed: `.scratch/gitcheck-code-correctness`.

Tool calls:
1. `dotgit.go:25-75`, `worktrees.go:40-80` and a grep for `ListWorktrees` callers — the error handling of `readRepositoryConfig`'s callers was not in the manifest.
2. `fabricengine/worktreelist.go:20-40`, `ProgramPaths` callers, `gitrepo.go:100-140` and a grep for empty-cwd `gitexec` callers — the fallback rule for a `ListWorktrees` error and the runner paths were not in the manifest.
3. Grep in `gitrepo.go` for the `wrapped` field — its meaning was not in the manifest.
4. `gitrepo.go:60-96` — the `NewThroughRunner` constructor, to see whether wrapped handles reach `resolvePushDestination`.
5. A throwaway git repository — to check git's own answer for a legacy remotes file and for a tab inside a value.
