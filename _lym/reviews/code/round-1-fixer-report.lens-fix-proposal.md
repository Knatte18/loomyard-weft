```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fix carried out (fix-proposal lens).

**1. MEDIUM: the F1–F3 route still halts the Land row when a moved HEAD breaks the build or the release gate.**
- **Changed text:** `_lym/landing/summary.md`, Design decisions, "When HEAD moved during the build or the release gate, the deploy writes no release and exits 0". Also the `doc.go` sentence "When a commit landed on the checkout in between, it writes no release and succeeds".
- **Evidence:** in `tools/deploy/main.go` `run`, HEAD is re-read only after `releaseGate.Run()` succeeds, and both `installBinary` and the gate return their errors first.
- **Case:** B lands mid-gate and a test fails on B's tree, or `go build` compiles a mix of A and B files and fails. The deploy exits non-zero and the row goes Stuck, although B's own deploy would cover A. F3 asked for the HEAD-moved case to end with exit 0.
- **Ways to resolve:** either re-read HEAD on those failure paths too, or narrow both sentences to "when the build and the gate pass".

**2. LOW: "an unchanged HEAD means the build saw commit A" (F1's premise) does not cover uncommitted merge state.**
- **Changed text:** the `main.go` comment "A signed release then names the commit lym was built and tested from".
- **Evidence:** Finalize's merge writes working-tree files before any commit (`internal/gitrepo/merge.go:38`, `git merge --squash` / `--ff --no-commit`).
- **Case:** a merge into the prime starts during `go build` and is aborted before committing. HEAD never moves, lym holds the merged files, its stamp says A, and it is signed. The window is narrow, since it needs a rolled-back merge.

**3. LOW: "a deploy of the newer commit signs a release" rests on F1's unverified premise.**
- **Changed text:** the `signRelease` refusal in `release.go`, and "a deploy of the newer commit signs one" in `doc.go`.
- **Case:** HEAD moves by a route with no Land row behind it, such as a hand squash merge or an operator commit in the prime. The deploy exits 0 and no release follows until someone deploys again. Nothing in the diff establishes that such a deploy happens.

I found nothing against the F4 proposal. I created no throwaway repositories.

Tool calls:
- grep for "tree changed since" and `ReleaseGateKey`: how the gate treats a tree change was not in context.
- grep for the merge flags in `gitrepo`, `fabricengine` and `landingshed`: how Finalize writes into the parent checkout was not in context.
