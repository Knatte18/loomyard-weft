# Keep lym's git out of unnamed bare repositories and submodules

Every git child `internal/gitexec` starts, except the unconfined `git config`, config listing, `--version` and `remote get-url` calls, now carries three more fixed overrides:
`-c safe.bareRepository=explicit`, `-c submodule.recurse=false` and `-c diff.ignoreSubmodules=all`.
They join `core.fsmonitor=false` in `fixedOverrides` (`internal/gitexec/confine.go`).

Why: a program that can write in a worktree can lay a bare repository, or a submodule, where a later git call made outside its confinement will find it.
With these keys git takes a bare repository only when the call names it with `--git-dir`,
never one it discovers from the directory it runs in,
and a command that would recurse into a submodule stays out of it.
A repository's own config cannot turn them back, since `-c` wins over every config file.

## What changes for callers

- A git call whose working directory is a bare repository now fails unless it names that repository.
  `gitrepo.NewBare(path)` returns a handle whose every run passes `--git-dir=.`;
  `gitrepo.New` stays for checkouts.
  The one production site that runs git inside a bare repository, the local bare seeding in `internal/fabricengine/seedlocalbares.go`, uses it.
- Tests that run git through `gitexec` or `gitrepo` inside a bare fixture repository now pass `--git-dir=.` or use `gitrepo.NewBare`.
  `fabricengine`'s shared test helpers `refAt` and `syncGit` are called with both kinds of fixture,
  so a test-only `gitArgsFor` adds `--git-dir=.` for a directory with no `.git` entry and a top-level `HEAD`.
  Raw `exec.Command` git calls and the `gitkit`/`hubforge` helpers do not go through `gitexec` and are unchanged.
- A `status` or `diff` through `gitexec` reports no change inside a submodule or committed nested repository.
  In a project that has submodules, a clean-tree check through `gitexec` no longer sees a modified submodule.
- The webster raw-git guard (`cmd/lym/rawgitmutation_test.go`) bans `gitrepo.NewBare(` as it bans `gitrepo.New(`.

## Design decisions

- The bare-repository opt-in is explicit at the call site rather than detected from the working directory.
  Detecting "this directory is a bare repository, so pass `--git-dir`" would accept exactly the planted bare repository the key exists to refuse.
- This narrows the route and does not close it, as the package doc now states:
  `git add` and the diff plumbing still enter a gitlink whatever those keys say,
  a filter driver a nested repository's own config defines, picked by a `.gitattributes` there, still runs,
  and a planted `.git` file's `gitdir:` line still sends git to whatever directory it names.

## Tests

`TestRun_EntersNoRepositoryTheCallDoesNotName` (`internal/gitexec/confine_unix_test.go`) drives real git:
a call in a bare repository is refused with a `*GitError` and succeeds once it passes `--git-dir=.`;
a repository whose own config sets `diff.ignoreSubmodules=none` and `submodule.recurse=true` reports no change from `status --porcelain` after a committed nested repository's file is modified.

## Docs

The `gitexec` package doc's Repository config section, the `gitrepo` package doc and the Repository programs rule of `pattern/PATTERN-gitrepo-client-boundary.md` state the new keys, the `--git-dir` opt-in and the remaining bounds.

## Merge danger

**Door:** two-way
**Blast radius:** git
