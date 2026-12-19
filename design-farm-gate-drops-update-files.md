# lym gate test -update on the farm reports a pass and drops the written files

`farm-gate-drops-update-files` · Task · bug, gate, farm · draft

Depends on: [`tent-policy-agent-cache`](design-tent-policy-agent-cache.md), [`git-reads-in-process`](design-git-reads-in-process.md), [`finalize-read-sharing`](design-finalize-read-sharing.md), [`fixture-pair-add-cheap`](design-fixture-pair-add-cheap.md), [`test-growth-guard`](design-test-growth-guard.md), [`farm-keep-runs-on-septim`](design-farm-keep-runs-on-septim.md), [`peer-slots-verb`](design-peer-slots-verb.md), [`test-cut-gate-report`](design-test-cut-gate-report.md)

Imported from [issue #512](https://github.com/Knatte18/loomyard/issues/512).

## What happened

A `lym gate test ... -update` call, meant to regenerate the golden file `settings-golden.json`, went to the farm.
It reported a pass and wrote nothing back to the worktree.
The note from the run:

> Regenerating `settings-golden.json` with `lym gate test ... -update` went to the farm, reported a pass and wrote nothing back to the worktree.
> Only `git status` showed it; `--host local` wrote the file.

## Why it is abnormal

The gate reports success while the effect the caller asked for is lost.
Nothing in the result says that files written on the remote host are dropped, so the agent can go on with a stale golden file.

## What to do

A gate call that passes `-update` to a test binary should run locally, or say that the farm drops written files.

Provenance: run-scripts-in-repo-language/burler-code-r2.md
