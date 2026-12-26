# Tackler cannot judge a stop at a detached chain commit

`tackler-detached-chain-head` · Task · bug, landing, shed · running · Code-Burler-Review

Imported from [issue #560](https://github.com/Knatte18/loomyard/issues/560), seen on build `eee484f0cee9` in a .NET hub.

A landing batch's gate runs in the leader's task worktree, detached at the chain commit.
A restore rewrote `packages.lock.json` there, Finalize could not put the worktree back on its branch, and the tackler could not judge the stop:

```
tackler: the worktree snapshot: gitrepo: HEAD is detached at <sha>, not on a branch
```

`54a7eba4d` discards what the batch gate changes in tracked files, so that halt no longer arises from the gate's own writes.

Still open: the tackler refuses any stop whose HEAD is detached (`settleFresh` in `internal/sheddriver/tackler.go`),
such as a leader killed during the batch gate after a rewrite, which still halts on resume.

To do: let the tackler judge a stop whose HEAD is detached at a chain commit.
