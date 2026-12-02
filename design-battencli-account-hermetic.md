# battencli tests seed their own account registry

`battencli-account-hermetic` · Task · bug, batten · running · Code-Burler-Review

## Seen (2026-12-02)

On the farm, 13 `internal/battencli` tier1 tests that create a worktree on `auto` fail in `CreateWorktree` with `no account number is registered on this machine`.
They read the real `HOME` and `XDG_STATE_HOME` account registry, and the farm user registers no Claude account.
They pass on Neve, where the operator's registry exists.

## Idea

Those tests seed their own account registry and login under the test's own `HOME` and `XDG_STATE_HOME`, so they pass on any machine.
