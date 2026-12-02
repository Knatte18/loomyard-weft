```yaml
lens: fix-claims
outcome: reported
```

Lens: fix-claims. I checked every sentence the fix added or rewrote that makes a claim about the code at HEAD.

**[MEDIUM] The landing rerun does not always run the failed tests alone, and its whole-command fallback leaves the skip gap open**
- **Changed text:** the D4 Bound sentence, "the landing verify's flaky rerun, `rerunTestFailure` in `internal/landingshed/verifygate.go`, which runs the failed tests alone and so never runs the budget check". The paragraph after it puts the drop of the verified-tree entry only at Webster's and Weaver's sites.
- **Summary:** `rerunTestFailure` runs the failed tests alone only when `gateslot.FailedTests` names them. Otherwise it reruns the whole gate command through `verifytree.Verify` on `g.paths`. A pass of that command writes the command's verified-tree entry for HEAD's tree. A later landing check on that tree then skips past the carried budget halt, and the fix adds no entry drop at landing.
- **Evidence:**
  - `internal/landingshed/verifygate.go:398-406`: `rerun := command` is replaced by `FailedTestsCall` only when `named` is true, and stays the whole command when `FailedTestsCall` errors.
  - `verifygate.go:327-331`: `runMarked` calls `g.verify(ctx, g.paths, site, command)`.
  - `verifygate.go:335-337`: the comment says "verifytree skips the run when its record already names the tree and the command".
  - `internal/verifytree/verify.go:387-388`: the skip.
  - `verify.go:499`: the entry write on a pass.
  - `internal/gateslot/runlog.go:444-449`: `FailedTests` returns false when the log has no failure report header.

I found nothing else wrong:
- The claims about Webster's and Weaver's whole-command rerun hold. A pass writes the entry at `verify.go:499` unless a commit landed mid-run (`verify.go:495-497`), and the next call skips at `verify.go:387-388`.
- Weaver's default seam is `verifytree.Verify` (`internal/weaverengine/verify.go:90-97`).
- The D2 sentence and the acceptance-criterion lines make no code claim that the code contradicts.

Tool calls:
- One grep read `runMarked` in `internal/landingshed/verifygate.go`, Weaver's `RunDeps.verify` seam and `gateslot.FailedTests`. My context held none of these, and I needed them to check whether the landing rerun goes through the verified-tree record and when it runs the failed tests alone.

I created no throwaway repositories.
