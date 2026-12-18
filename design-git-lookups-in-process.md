# Read remote URLs and repository config in process

`git-lookups-in-process` · Task · enhancement, git, gate · running · Code-Burler-Review

## Seen

`docs/research/test-git-call-sources.md`: `git config --list` and `git remote get-url`,
which the production git layer (`internal/gitexec`, `internal/gitrepo`) starts before the call it was asked for,
are 20 percent of all git processes in seven git-heavy test packages, on the fixture side and the code side alike.
They run in production too.

## What to build

The production git layer reads a remote's URL and a repository's config in process, through go-git or `internal/dotgit`,
and keeps a config read across the worktrees of one repository for the life of one call where that is safe.
Every write of config and every network call stays with git.
A read in process gives the same answer git does, including `include` and `includeIf` sections and the worktree's own config.

## Measure

State the result in git calls and processes of the seven packages from `lym gate report`'s `package_costs`, never in wall seconds.
