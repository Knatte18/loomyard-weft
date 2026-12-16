```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fixer carried out, and look for cases where one is wrong or breaks something.

1. **LOW.** Changed text: the `RootAtASubfolderAnchorIsCleared` row and the comment "it runs with `harden sandbox clear` as its arguments, at the worktree's anchor" in `internal/pairteardown/sandboxclear_integration_test.go`.
   - **Summary:** F3's proposed row pins only the lookup, not the directory the clear verb is spawned in, so half of the earlier break is still uncovered.
   - **Evidence:** `sandboxclear.go:35` sets `cmd.Dir = anchor`. The stand-in `true` ignores its cwd, so changing that line to `cmd.Dir = pair.WorktreePath()` leaves every row passing, because the root directory exists. A subfolder-anchored hub would then spawn the verb at the root, which the strict cwd gate refuses.
   - **The review's "Unverified" point can be settled:** a stand-in script written under `t.TempDir()`, such as `#!/bin/sh` followed by `[ -d .lym/harden-sandbox ]`, checks the cwd. `exec.LookPath` accepts its path.

No other case found. F1's judge and fixer wording matches the lookup order in `pattern.ReadOverview`. F4's "An empty `WorktreeRoot` yields no PATTERN directive" still holds (`pattern.go:139`). The F2, F5, F6 and F7 changes hold.

Outside my lens: the refusals at `hardenshed/round.go:23`, `hardenshed/reap.go:148`, `shedadapters/bouncer.go:1712` and `landingshed/finalize.go:349` still say "in the task worktree". The fix did not touch them.

Tool calls:
- One grep for `harden sandbox clear`, plus `TreeDirs`, `ReadOverview` and `Directive` in `pattern.go`: my context did not hold the other refusal texts or the lookup code.

Throwaway repositories created: none.
