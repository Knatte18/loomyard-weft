```yaml
lens: fix-affected-set
outcome: reported
```

Lens fix-affected-set: check that the F1 and F2 changes cover every member of their sets, the `holdOrchReserve` callers and the orderings that need the hold.

**F1 (callers of `holdOrchReserve`)**
- Covered. The search shows five call sites, `accountrow.go:281`, `accountreserve.go:95`, `accountverbs.go:238`, `accountswitch.go:93` and `accountadmit.go:61`.
- All five match the new five-argument signature.
- `SwitchAccount` is the only one that passes a nonzero `exclude`, via `excluded`.
- No test calls `holdOrchReserve` directly.
- The `exclude` parameter is documented in the doc comment.

**F2 (orderings that need the hold)**
- No finding on `AccountOrder`. It now holds the reserve when `AccountDir != ""`.
- The interface doc (`accountkeeper.go:90`), the `doc.go:191` line and the `AccountCandidate` doc stay true, as the review expected.

**Orderings without the hold**
- LOW: `accountverbs.go:317`, in the account overview's `overview.Next`, is the only one the review didn't name.
  - Changed text: none. The fix left the site as it was.
  - It calls `nextAutoPick(orderCandidates(...))` with no `holdOrchReserve`. `ShowAccounts` at `accountverbs.go:238` computes the same "next auto pick" with the hold.
  - In a task worktree past the reserve, the two views can name different next accounts.
  - I did not read the enclosing function's signature or its callers, so I can't say whether it runs in a task worktree. If it is a hub-level view, there is no defect.
- No finding: `accountverbs.go:119` (`ResolveAccount`) and `accountenv.go:245` (`unboundAccount`).
  - `unboundAccount` is the pick for a launch with no worktree account.
  - `ResolveAccount` resolves a setting value to an account. I read it as not a task pick, but I did not check its callers.
  - The review's focus verdicts did not list either as a task pick path.

**Unchecked:** whether `ResolveAccount` has a task-worktree caller that actually launches on its result.

**Tool calls (2):**
1. `grep` of `holdOrchReserve(`, `orderCandidates(` and `AccountOrder`/"auto pick takes" across `internal`. My context only held the files the fixer read.
2. `sed` of `accountenv.go:232-262`, `accountverbs.go:100-125` and `accountverbs.go:300-322`. My context lacked the three unhedged `orderCandidates` sites.

No throwaway repositories created.
