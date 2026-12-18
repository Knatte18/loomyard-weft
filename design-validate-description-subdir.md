# loom validate-description refuses from a subfolder of the worktree

`validate-description-subdir` · Note · bug, loom, cwd

Imported from [issue #502](https://github.com/Knatte18/loomyard/issues/502).

## What happened

An agent changed into a subfolder of its worktree early in the session.
The shell stayed there for the rest of the session.
`lym loom validate-description` later refused to run from that folder.
It ran only when called through `env -C <anchor>`, with the anchor being the folder the task's solution lives in.

The agent's note:

> One early `cd` into a subfolder of the working directory stuck for the rest of the session,
> and `lym loom validate-description` later refused to run until called through `env -C` at the anchor.

## Why it is abnormal

Other lym verbs resolve the task from the worktree, so a verb that needs the exact anchor as its working directory is the odd one out.
An agent that did not stray from the anchor would never see the refusal, and one that did gets no hint of the cause.

## What to do

Make `lym loom validate-description` find the anchor from any folder inside the worktree.
When it must keep refusing, make the refusal name the folder it expects and the `env -C` way forward.

trip-in-faster-than-openlab/Darn-Write.md
