```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fix carried out (F1, F3, F6; F5 was extended).

**Finding**

- **LOW.** Changed text: "starts no process", in `battenWatchedInStep`'s doc (`internal/battencli/notices.go`), `ParentOrchHeld`'s doc (`internal/orchcli/notify.go`) and `_lym/landing/summary.md`.
  - **What is wrong:** the claim is not unconditional.
  - **Evidence:** the file-only walk reaches `fabricengine.PrimeName` through `WorktreeOrPrime`/`Prime` and `FixedStrandName`. `PrimeName` calls `List`, which falls back to `listFromPorcelain`, a git process, on `dotgit.ErrRefStorage` (`internal/fabricengine/worktreelist.go:25-29`).
  - **Effect:** in a hub whose ref storage takes that fallback, this path can start git on every tick for each running run with a held driver lock. Elsewhere the claim holds.

No other breakage found:

- **F1, convergence:** a marker that is out of step costs probe passes until one rewrites it. Where the file-only and probed walks disagree, the run either keeps its probe passes (the safe direction) or has the stale case that the summary already states.
- **F3:** every error from `childDriving` now stays within that run.
- **F5 and F6:** the new text agrees with the conditions in the code.

No tool calls made and no throwaway repository created.
