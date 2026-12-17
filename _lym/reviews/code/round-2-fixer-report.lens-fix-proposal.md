```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposal behind F1, which the fixer carried out as proposed.

**LOW: the add's second tenter start can be refused on lym's own `index.lock`**
- **Changed text:** `HostGit.addInOwnStart`, called from `stageThroughCopy` in `internal/fabricengine/hostgit.go`.
- **Premise that holds:** a later hold on a start that `h.runner` already holds searches only the git directories the first look skipped (tenter v0.10.0, `cli/hold_linux.go`, `hold`). So in the steady case the add is not refused.
- **Case where it fails:** holds are per registered `git_check` start. Suppose a second such start over this worktree registers after `h.runner` started and before the add. The add's `lym tenter freeze` is then that start's first hold. It searches the worktree's git directory, finds the `index.lock` that `stageThroughCopy` holds, and refuses.
- **Same result:** `h.runner` started unfrozen and the first registration lands before the add.
- **Effect:** the stage is refused with the index unchanged, and a retry works. In the first case, the stage went through the already-running shell before this change. tenter's lock-file refusal advises ending the start and removing the lock file if it is still there, although the lock is lym's own. That the refusal text reaches the user unchanged is inferred from `FreezeRefusedError`, not driven.
- **What would close it:** nothing small. The ruling requires this second start, so recording it as a known bound is enough.

Nothing else in the proposal broke under the cases I built:
- A forged request during a step's last git still surfaces through `Close`.
- The shipped host git policy has no `git_check` section, so the add's freeze does not freeze `h.runner`'s own tenter.

Outside this fix: if `h.runner` is not yet running or was suspended when `stageThroughCopy` takes `index.lock`, its own start under the freeze verb meets the same refusal. The code did this before the change.

Tool calls, none of which created a throwaway repository:
1. Listed tenter's module and grepped for lock handling, to locate the hold code; my context had no tenter source.
2. Listed `internal/gitcheck` and grepped it for locks, for the same reason.
3. Grepped tenter's `cli` for the shared-hold logic, to find the file.
4. Read `hold_linux.go` and `freeze_linux.go` spans, to check the "shares a live hold" claim.
5. Grepped `hostgitpolicy` for `git_check`; my context had not shown the policy.
