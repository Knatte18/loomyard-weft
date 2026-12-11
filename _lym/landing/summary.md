# Keep git children out of unnamed bare repositories and submodules

## What changes

Every confined git child in `internal/gitexec` now starts with three more fixed overrides, beside `core.fsmonitor=false`:

- `safe.bareRepository=explicit`: git takes a bare repository only when the call names it with `--git-dir`, never one it finds from the directory it runs in.
- `submodule.recurse=false`: a command that would recurse into a submodule stays out of it.
- `diff.ignoreSubmodules=all`: a status or diff reports no change inside a submodule.

A tented program could otherwise plant a bare repository or a submodule in a worktree and time it to a host git call.
The overrides narrow that route and do not close it.
`git add` and the diff plumbing still enter a gitlink whatever these keys say.
A filter driver that a nested repository's own config defines, picked by a `.gitattributes` there, still runs.
A planted `.git` file's `gitdir:` line still sends git to whatever directory it names.
The package doc's Repository config section states the three keys and these bounds.

## Knock-on changes

`safe.bareRepository=explicit` makes git refuse a bare repository it is only run inside, so the callers that run git in one needed a way to name it:

- `gitrepo.NewBare(path)` wraps a bare repository like `New` and starts every git run of the handle with `--git-dir=.`.
  `Repo` carries the option in a new `gitDirArgs` field that every `run*` helper prepends.
- `internal/fabricengine/seedlocalbares.go` and `internal/loomcli/pusher_integration_test.go` now open their bare repositories with `NewBare`.
  The other integration tests that run git in a bare repository through `gitexec.Run`, `RunGit` or a local helper add `--git-dir=.` by hand.
- Any caller outside this diff that runs git inside a bare repository without `--git-dir` now fails.
- `diff.ignoreSubmodules=all` would hide a staged gitlink change from lym's own staged-change checks.
  `StageAndCommit`, `StageAllAndCommit`, `CommitEmpty`, `CherryPick`, the merge's staged check, `NewPathsIn`, `StagedPaths` and `ChangedPaths` pass `--ignore-submodules=none` on their `diff` calls to keep reporting them.
- The raw-git-mutation guard in `cmd/lym/rawgitmutation_test.go` bans `gitrepo.NewBare(` as it does `gitrepo.New(`, so the new constructor is no way around the fabric.
- `pattern/PATTERN-gitrepo-client-boundary.md` and the `gitrepo` package doc state the new rule and the constructor.

## Tests

`TestRun_EntersNoRepositoryTheCallDoesNotName` in `internal/gitexec/confine_unix_test.go` drives real git.
It checks that a bare repository is refused as the run directory and taken with `--git-dir=.`.
It also checks that a `status` and a `grep` in a repository whose own config asks for submodules reach nothing inside a modified one.

## To check by hand

- `confine_unix_test.go`: the submodule half of the new test sets `submodule.recurse` to `true` in the repository scope and checks `grep` and `status`.
  The test may still pass if `submodule.recurse=false` alone is dropped from `fixedOverrides`, since `diff.ignoreSubmodules=all` and the grep's own handling might carry the result.
  Remove that one override and run the test to see whether it fails.
- Nothing ran against a git older than the version in use here; the keys come from a README tested on git 2.53.

## Merge danger

**Door:** two-way
**Blast radius:** git
