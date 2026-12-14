# Name git -C as the form a fork's throwaway repository passes in

A Burler fork that checked git behaviour in a throwaway repository under `.scratch/` failed its round.
The command reached the repository it had just created through `--git-dir`:

```sh
d=.scratch/gitcheck-fix-claims; git init -q $d; ...; a=$d/.git; git --git-dir=$a reset --soft HEAD~1
```

The fork audit counts every state-changing git call under `--git-dir` or `--work-tree`,
and its error called the target "a directory the audit cannot resolve", which did not tell the fork how to reach its own repository.

## What changes

- `describeGitDirectory` in `internal/burlerengine/cluster.go` gives a call under `--git-dir` or `--work-tree` its own wording.
  The error now names the option and says a fork reaches a repository it created only through `git -C <dir>`.
  A new `gitInvocation.repositoryApart` field, set by `parseGitInvocation`, tells this case apart from a bare `cd` or `cd -`,
  which keeps the wording about an unresolvable directory.
- Both fork prompts, `contracts/stencils/burler/burler-cluster-fan.md` and `contracts/stencils/burler/burler-fix-self-check.md`,
  tell forks to reach a throwaway repository only through `git -C`, since a write under `--git-dir` or `--work-tree` breaks the rule.
- The package doc and the `mutatingGitCommands` doc give the reason these calls stay counted.
- A row in `TestAuditClusterRound` runs the reported command and checks the new wording.

## Design decisions

- Calls under `--git-dir` and `--work-tree` stay counted, and the audit does not try to resolve the paths they name.
  Under `--git-dir` alone, git takes the directory it runs in as the working tree.
  In the reported command that directory is the starting directory, outside every repository the fork created.
  A `git --git-dir=$a add .` or `reset --hard` from there would write into the target's working tree.
  So resolving the path would not let the reported command pass.
  Telling forks the form that does pass, `git -C <dir>`, prevents the failure without loosening the audit.

## Merge danger

**Door:** two-way
**Blast radius:** burlerengine
