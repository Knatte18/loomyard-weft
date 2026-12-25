# Weave halts for a manual parent merge when the branch lacks a cost baseline's commit

`weave-batch-gate-parent-merge` · Note · enhancement, weaver, gate

Imported from [issue #545](https://github.com/Knatte18/loomyard/issues/545).

**What happened.** A run halted `blocked` at Weave because its branch lacked the commit on the parent branch that set a package's test cost baseline. The stop asked for a parent merge by hand, and a second attempt stopped on the same thing:

> batch [name] stopped: run `lym fabric merge-in main` in the [task] worktree (HEAD still lacks [commit], which set the shedengine tier1 cost baseline), then re-run `lym gate test --gate card --card [card]`
> way forward: fix what the stop names, then re-step the Weave row

**Why it is abnormal.** The gate judges a card against a baseline set by a commit the branch does not have, and the run waits on an operator for a step lym can name exactly. The landing gate already merges the parent branch itself.

**What to do.** Either merge the parent branch in Weave when a budget finding says the branch lacks the baseline's landing (escalating only on a conflict), or judge the card against the baseline of the branch's own history.

Provenance: test-cut-shed/loom-halt.md, test-cut-shed/loom-halt-2.md
