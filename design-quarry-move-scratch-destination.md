# quarry move refuses a destination under .scratch

`quarry-move-scratch-destination` · Task · bug, quarry · running · Code-Burler-Review

Imported from [issue #559](https://github.com/Knatte18/loomyard/issues/559).

`lym quarry move` refuses a destination under `.scratch`:

> `lym quarry move` refuses a destination under `.scratch` with "path escapes from parent", so a span to be dropped went through a throwaway file inside the package.

This is abnormal because `.scratch` is where lym tells agents to put scratch files, and it is a link to a directory kept for the task.
The likely cause is that the path check resolves the link and finds it outside the worktree.
The workaround puts a throwaway file in a source package, where it can be committed by mistake.

What to do: let `lym quarry move` accept a destination under the worktree's `.scratch` link, or give it a way to delete a span.

Provenance: peer-join-and-roles/weaver-07-peers-learned-a1.md
