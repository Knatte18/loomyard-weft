# Name git -C as the form a fork's throwaway repository passes in

A Burler run failed because the fork audit counted a probe in a throwaway repository under `.scratch/`.
The fork had created the repository itself, then reached it through `--git-dir`:

```sh
d=.scratch/gitcheck-fix-claims; git init -q $d; ...; a=$d/.git; git --git-dir=$a reset --soft HEAD~1
```

The audit counts a state-changing git call under `--git-dir` or `--work-tree`,
and nothing told the fork to use `git -C <dir>` instead.
The fork prompts and the audit's errors now do.

Closes #461

## What changes

- Both fork prompts, `contracts/stencils/burler/burler-cluster-fan.md` and
  `contracts/stencils/burler/burler-fix-self-check.md`, tell forks to reach a throwaway repository only through `git -C`.
- The audit error for a state-changing call under either option names the option and `git -C <dir>`.
  It used to say "a directory the audit cannot resolve", wording now kept for a bare `cd` or `cd -`.
- A push under either option, and a push after a `git remote` change under either, get their own rules in
  `internal/burlerengine/cluster.go`, each naming `git -C <dir>`.
- After a bare `cd` or `cd -`, `git -C` passes only once a `cd` to a path starting at `/` or `~` precedes it.
  The two push errors always say so; the other error adds it only when a bare `cd` or `cd -` preceded the call.

## Design decisions

- Calls under `--git-dir` and `--work-tree` stay counted, and the audit does not resolve the paths they name.
  Under `--git-dir` alone, git takes the directory it runs in as the working tree, wherever the repository lies.
  Under `--work-tree` alone, git finds the repository from that directory but works on the files of the named tree.
  Telling forks the form that passes avoids loosening the audit.
- One case is stricter than before: a push under either option now counts even when its destination is a path inside
  a repository the fork created.

## To check by hand

- That no push error under `--git-dir` or `--work-tree` omits `git -C`:
  see `pushMutates` and `recordRemote` in `internal/burlerengine/cluster.go`.

## Merge danger

**Door:** two-way
**Blast radius:** burlerengine
