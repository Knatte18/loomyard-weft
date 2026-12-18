# Read repository config and remote URLs in process

Before each command it was asked to run, the production git layer started two other git processes:
`git config --list --show-scope --show-origin -z` to build the `-c` overrides of a repository's program-running keys,
and `git remote get-url [--push]` to find the host a remote command reaches.
These lookups were about a fifth of all git processes in the seven git-heavy test packages
`docs/research/test-git-call-sources.md` studies, and they run in production too.
This change reads both answers in process and starts git only where that read could answer differently from git.

## What changes

- `internal/dotgit` gains `ListConfig`. It lists the config git sees in a directory, as `git config --list --show-scope` does.
  It finds the repository as git does: through a `.git` entry, from inside a git directory, or from a `--git-dir` the call names.
  It stops below each `GIT_CEILING_DIRECTORIES` entry.
  It reads the system, global, repository and worktree files in git's order.
  It follows `include.path` and the `gitdir:`, `gitdir/i:` and `onbranch:` conditions of `includeIf`,
  through a port of git's wildmatch.
  Its file parser follows git's syntax: quoting, escapes, line continuations, comments, CRLF line endings, a BOM,
  and subsection spelling in both header forms.
  A file's parse is kept while the file keeps its identity, size and modification time.
  So the config file the worktrees of one repository share is parsed once for all of them.
  `readRepositoryConfig`, which reads the repository format for the worktree list, now goes through the same parser.
- Wherever git's answer could differ, `ListConfig` fails with `ErrConfigUnsupported` and the caller asks git as before.
  That covers a `hasconfig:remote.*.url:` condition, a file git refuses, an unknown repository format,
  an include path naming another user's home or git's prefix, and a bare repository while `safe.bareRepository` is set.
  It also covers a tab inside an unquoted value, which git releases read differently,
  and a gitdir condition only a symlink decides.
- `internal/gitexec` builds its overrides from this read, still kept per directory under the existing file stamps.
  It lists the config with git only while an environment variable it does not follow is set:
  `GIT_CONFIG`, `GIT_CONFIG_PARAMETERS`, `GIT_CONFIG_COUNT`, `GIT_COMMON_DIR`, `GIT_OBJECT_DIRECTORY`
  or `GIT_DISCOVERY_ACROSS_FILESYSTEM`.
  The system config file's place comes from `GIT_CONFIG_SYSTEM` or `GIT_CONFIG_NOSYSTEM`,
  or else from one `git var GIT_CONFIG_SYSTEM` per process.
- `gitexec.RemoteURL` answers what `git remote get-url` prints from the same config.
  It applies `pushurl`, the longest `insteadOf` prefix and `pushInsteadOf` as git does,
  and refuses a name that no local or worktree entry configures, as git does.
  It runs `git remote get-url` for a remote with no URL, which git answers from its legacy remote files,
  and for an empty or value-less URL key or rewrite.
  The host gate and `gitrepo`'s push destination use it in place of their own `remote get-url` processes.
- Writing config and every network call still go through git.

## Design decisions

- Falling back to git rather than reproducing every corner keeps the read's answer equal to git's.
  The constructs left to git are rare in practice, and the measured cut shows the common path stays in process.
- The cross-worktree keep is a per-file parse cache.
  It holds while a file stands unchanged, so it is safe across worktrees and across calls,
  since the conditions are evaluated per worktree on every read.
- Two documented bounds remain.
  A key git refuses only where a command reads it, such as a `core` key with no value, fails no read here.
  git's check of a repository's owner and its stop at a mount point are not followed;
  a repository either would make git refuse or miss is read.
- `internal/dotgit`'s tests now start git where they started none for config before:
  one `git config --list` per parity layout, the comparison itself.
  The layouts' repositories, a linked worktree's included, are written by the test rather than by `git init` and `git worktree add`,
  so the package's git processes rise from 36 to 45, and its cost baseline is raised for that rise.

## Tests

- `TestListConfig_MatchesGit` compares `ListConfig` with git's own listing over 12 layouts.
  The layouts cover the file syntax, includes, gitdir and onbranch conditions, a linked worktree with its own config,
  a bare repository found from inside and named by `--git-dir`, a ceiling and a directory in no repository.
  Each layout also asserts which included keys took effect.
  Three rows pin that a hasconfig condition, a tab between words and a malformed file are left to git.
- `TestRemoteURL_MatchesGit` compares `RemoteURL` with `git remote get-url`, fetch and push, over 12 configs.
  These include rewrites, a remote set only globally, an included remote, and the configs left to git.
- A gitkit helper, `GitWithEnv`, runs git under a chosen environment for these comparisons.

## Result

Git processes and git calls of the seven packages' heaviest test runs.
Before is each package's recorded baseline; after is a run of this branch's production code.
All tests passed in both runs.

| package | processes before | processes after | git calls before | git calls after |
|---|---|---|---|---|
| `fabricengine` | 13,164 | 10,003 | 13,161 | 10,000 |
| `battencli` | 13,199 | 10,557 | 13,199 | 10,557 |
| `boardengine` | 7,111 | 5,773 | 7,111 | 5,773 |
| `pairteardown` | 6,637 | 5,253 | 6,628 | 5,244 |
| `fabriccli` | 6,057 | 4,981 | 6,057 | 4,981 |
| `beamcli` | 4,742 | 3,777 | 4,742 | 3,777 |
| `landingshed` | 3,604 | 2,845 | 3,604 | 2,845 |
| all seven | 54,514 | 43,189 | 54,502 | 43,177 |

That is 11,325 fewer processes, 20.8 percent, against the 10,807 lookups the study counted.
An earlier run, before the read followed `GIT_CEILING_DIRECTORIES`, which every test binary sets, came to 48,339 processes:
only the `remote get-url` processes were gone then.

The research study's preamble and index entry record that its lookup recommendation was acted on.

## Merge danger

**Door:** two-way
**Blast radius:** gitexec
