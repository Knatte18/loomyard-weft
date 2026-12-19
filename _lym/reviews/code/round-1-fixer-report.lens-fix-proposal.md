```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer carried out as proposed (F1, F3, F4, F6, F7, F8).

**1. MEDIUM: F3's proposal stops a batch landing that holds a non-leader's stated test rise.**
- **Changed text:** `internal/gatecli/testcounts.go`, `RaisedBy(pkg, e.slug, …)`.
- **The case:** task B adds a top-level test to package P, states the rise with `lym gate baseline raise`, and queues. Task A leads a batch with B in it.
- **Why it fails:** `gateChainCommit` (`internal/landingshed/finalize_batch.go:615`) runs the gate on the chain commit in the leader's worktree. `e.slug` comes from `originSlug(location)`, so it is A (`internal/gatecli/run.go:230`). The chain sits on the parent head, so B's test counts past the merge base, and A has no rise of P.
- **Result:** there is a test count finding, `judgeBatchGate` returns `batchGateBudgetOnly`, and the batch is given up. Before the fix, `Holds` passed it. Each run then lands alone, so nothing wrong lands, but the sanctioned raise now defeats batching and wastes a whole chain gate.
- **What still passes:** the batch goes through only if the leader happens to have its own rise of P.
- **Direction:** the count check on a chain gate needs to honour the rises of every task the chain covers, or this cost needs to be accepted and stated.

**2. LOW: F6's comment rewrite says a test count halt is transient.**
- **Changed text:** `internal/landingshed/handback.go`, the doc comment on `HaltKind.Transient`.
- **What it now says:** a landing halt of this kind "can pass when the landing gate runs again, with nothing changed", and that this is true for "test packages over their time budget, cost baseline or test count".
- **Why it is false:** the count is a static parse compared with the merge base, so a rerun with nothing changed always finds it again. The code does return true for `HaltBudgetOnly`, which covers count-only results, so the comment now states outright a behaviour that cannot happen for a count finding.
- **Direction:** the comment should say that a count finding does not pass on a rerun.

No further breakage found in the F1, F4, F7 or F8 proposals. I created no throwaway repository.

Tool calls:
- One Bash read of the `e.slug` wiring in `run.go` and `originSlug`, `gateChainCommit`, the `Transient` callers and `newRatchetPolicy`. My context did not show where the batch gate runs or which slug it judges under.
