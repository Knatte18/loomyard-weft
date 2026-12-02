```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. It maps each change in the diff to the Goal's Wish bullets and checks each bullet for a change that builds it.

**The decisions.** The record has no `Added after Discussion` entries, so the decisions are the Goal's Wish bullets:
- **W1:** one verb resolves the head branch through GitHub, fetches it and makes a pair tracking origin's head, with no throwaway branch forked or pushed.
- **W2:** the pair's records stay local, or sit under a name that cannot collide with the author's branches.
- **W3:** the pair is recorded as a review pair, so the dobby does not report it as an orphan, and it is removed when the pull request closes or the operator removes it.
- **W4:** an interactive review agent opens in the pair with the pull request number and the hub's review skills, like `lym shuttle open`.
- **W5:** a fork's pull request is refused or handled explicitly.
- **W6:** nothing pushes to the author's branch unless the operator asks.

**Each change and the decision it traces to:**
- **C1. `AddOptions.OriginBranch`:** `fabricengine/add.go`, `fabricengine/remoteleftover.go`, `fabriccore/add.go`, `fabriccore/remoteleftover.go`, and the rows and subtests in `add_test.go`, `remoteleftover_test.go` and `broadflows_test.go`. Traces to W1, and to the "nothing forked" part of W6.
- **C2. `prreview/head.go`, `export_test.go`, `head_test.go` `TestHeadOf`:** the pull request read and the fork flag. Traces to W1 and W5.
- **C3. `prreview/review.go` and `review_test.go`:** the refusals, the pair over the head branch, and no push. Traces to W1, W5 and W6.
- **C4. The review-pair record and the dobby read:** `prreview/record.go`, `lymdirs.ReviewPairDirName`, `battencli/leftoverpairs.go` `DobbyOrphans`, and `head_test.go` `TestOpenReviews`. Traces to W3.
- **C5. `prreview/agent.go` `OpenAgentWithShuttle`:** traces to W4.
- **C6. The CLI wiring:** `internal/prcli/cli.go` and its mount in `cmd/lym/main.go` trace to W1, since the Wish asks for "one verb". The `cmd/lym/sandbox_coverage_test.go` exclusion, the `docs/overview.md` rows and the `pattern/PATTERN-cli-cobra.md` deviation bullet are forced by the new modules.
- **C7. `prreview/doc.go` and `testmain_test.go`:** forced by the new package.
- **C8. Commits a7e19896 and 5d888380:** the `pullrequest` reader and its revert. They change nothing net and leave no hunk in the diff.

No change is unrequested scope.

**Each decision and the changes that build it:**
- **W1:** C1, C2, C3 and C6. Built.
- **W2:** C3 only, and only partly. Add pushes nothing, but the records branch is named `<head-branch>-weft` and is pushed to origin when the pair is removed (finding 1).
- **W3:** C4. The pair is recorded, kept while its pull request is open, and torn down as an orphan once it closes or merges. The operator's removal goes through the existing `lym fabric remove pr-<n>`, and the next record write drops its entry. Built.
- **W4:** C5 and C3. The agent opens through `lym shuttle open` with the `pr-reviewer` skills plus the hub's language skills. The pull request number reaches it only through the role `pr-<n>-review`, because `lym shuttle open` has no prompt flag (`internal/shuttlecli/open.go:117-122`). That matches the Wish's "like `lym shuttle open`", so this is no finding.
- **W5:** C2 and C3, which refuse a fork's pull request (`review.go`, the `head.FromFork` case). Built.
- **W6:** C1 and C3. Add forks and pushes nothing. A plain remove deletes nothing on origin, and only an operator-passed `--remote` reaches `deleteTaskBranchAtTip`, which counts as the operator asking. Built.

**Findings:**

1. **BLOCKING, class `scope`.** Location: `internal/prreview/review.go`, the `fabricengine.NewTopology(cfg).Add(prime, slug, fabricengine.AddOptions{OriginBranch: head.Branch})` call.
   - Summary: W2 is only partly built.
     - The review pair's records branch is `fabriclayout.RecordsBranchName(head.Branch)`, the author's branch name plus `-weft`. That is the same name the author's own records branch has when the author's branch is a pair branch.
     - The records do not stay local. Every removal, whether `lym fabric remove pr-<n>` (which the verb names) or the dobby's orphan teardown through `pairteardown.RemoveOrphanPair` (which calls `td.Run`, then `Remove`), pushes the weft tip to origin.
     - So the Wish's named side effect, "a records branch named after someone else's branch", survives. Nothing in the diff gives the review pair a non-colliding records name or keeps the teardown from pushing it.
   - Evidence:
     - `internal/fabricengine/add.go:418`: `weftBranch := fabriclayout.RecordsBranchName(codeBranch)`, with `codeBranch = opts.OriginBranch` at lines 402-403.
     - `internal/fabriclayout/branchname.go:11-12`: the name is `warpBranch + weftname.Suffix`.
     - `internal/fabricengine/remove.go:3` and `:70`: "The child pushes the weft tip and the archive tag to origin". It does this with or without `remote`.
     - `internal/pairteardown/leftover.go:72`: the orphan teardown runs `td.Run`.
     - `internal/prcli/cli.go`, the `Long` text: "the pair's records stay local". `_lym/landing/summary.md`: "The pair's records stay local".

No other scope findings.

Tool calls: none. Everything came from the inherited context. I created no throwaway repositories.
