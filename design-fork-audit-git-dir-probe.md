# Fork git audit halts a run over a probe in a throwaway repository under .scratch

`fork-audit-git-dir-probe` · Note · bug, burler

Imported from [issue #461](https://github.com/Knatte18/loomyard/issues/461).

**What happened.** A run halted `failed` at `Plan-Burler-Fix` (anomaly `producer-hard-failure`).
The fixer fork probed git behaviour in a throwaway repository it created under `.scratch/`, addressing it through shell variables (`git -C $d ...`, `git --git-dir=$a ...`).
The audit reported:

```
burler: twill fixer fork ran a git-mutating command (...), counted as a state-changing git command outside every repository the fork created, run in a directory the audit cannot resolve, after --git-dir, --work-tree, a bare cd or cd - — a fork must never run a state-mutating git command that may change a repository it did not create; way forward: inspect the target's working tree, HEAD, branches, tags and remotes for what the fork changed, undo it, and resume the run
```

The command's opening was `d=.scratch/gitcheck-fix-claims; git init -q $d; git -C $d ... commit -q --allow-empty -m one`, and it later ran `a=$d/.git; git --git-dir=$a reset --soft HEAD~1`.

**Why it is abnormal.** Agents are told that a throwaway repository under `.scratch/` for checking git behaviour is allowed.
The audit could not resolve a variable assigned in the same command, so an allowed probe ended the row.

**What to do.** Resolve literal assignments made earlier in the same command in the fork audit, or refuse the command before it runs with a message naming the literal-path form, instead of halting the run afterwards.

Provenance: tent-git-shim-broker/loom-halt-2.md
