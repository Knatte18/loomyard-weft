# Burler fork audit fails a run on a push to a bare repository the fork created in the same command

`burler-fork-audit-bare-repo-push` · Task · bug, burler, process · draft

Depends on: [`guards-refused-scoper-none`](design-guards-refused-scoper-none.md), [`gates-skip-guards-and-new-tests`](design-gates-skip-guards-and-new-tests.md), [`fork-git-guard-heredoc-data`](design-fork-git-guard-heredoc-data.md)

Imported from [issue #491](https://github.com/Knatte18/loomyard/issues/491).

## What happened

A run halted `failed` at `Discussion-Burler-Review` (anomaly `producer-hard-failure`) because the burler fork audit counted a `git push` as a mutation of a repository the fork did not create.
The fork had created that repository itself: it ran `git init -q --bare` for the origin and `git init -q -b main` for the working repository, both under its `.scratch/` directory, in one command, and removed them at the end.

Halt text, in part:

```
review: burler: fork "<fork transcript>.jsonl" ran a git-mutating command ("d=<worktree>/.scratch/gitcheck-existing-paths; git init -q --bare $d/o.git && git init -q -b main $d/w && ... && git -C $d/w remote add origin $d/o.git && ... && git -C $d/w push -q origin HEAD:refs/lym/heads/main && ... && git -C $d/w push -q --force origin HEAD:refs/lym/heads/main && ...; rm -r <worktree>/.scratch/gitcheck-existing-paths"), counted as a push under or after a git config key, or unexpanded text that may hold one, that may redirect it — a fork must never run a state-mutating git command that may change a repository it did not create; no target change was found: the audit found no write or edit call and no state-changing git command outside a repository a fork created, and the push from <worktree>/.scratch/gitcheck-existing-paths/w went to a destination the audit could not place; way forward: check that destination is neither the target's repository nor one of its remotes, and resume the run
```

## Why it is abnormal

The audit's own text says it found "no state-changing git command outside a repository a fork created" and "no target change", yet it failed the run.
The push destination is `$d/o.git`, a bare repository created earlier in the same command, but the audit could not place it because the path sits in a shell variable (`$d`) and the push follows a `git config`-style key (`remote add origin`).
The throwaway-repository-under-`.scratch/` pattern is one the agent instructions allow ("A throwaway repository made under `.scratch/` to check how git behaves holds no project"), so a fork doing it hard-fails the run and needs a manual resume.

## What to do

- Resolve a variable assigned earlier in the same command (here `d=...`) before placing a push destination, or resolve the remote URL from the `git remote add` in the same command.
- Treat a push whose destination was created by `git init --bare` in the same command, under `.scratch/`, as inside a repository the fork created.
- Alternatively, downgrade "destination the audit could not place" with no target change found from a hard failure to a recorded warning.

provenance: hubforge-pair-templates/loom-halt.md
