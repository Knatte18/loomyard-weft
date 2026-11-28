```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the change set agrees with its siblings and cross-references.

1. **LOW** — `internal/burlerengine/doc.go`, rewritten sentence at lines 108-109: "no write or edit call, and no git command that may change the target" overstates the no-target-change case when there was a push.
   - Evidence: in that case the counted push may change the target. The message at `cluster.go` `violationWayForward` says its destination "could not [be] place[d]" and asks the reader to check it is not the target's repository or one of its remotes.
   - The message now says "no state-changing git command outside a repository a fork created", and the package doc doesn't match it.
   - The `targetUntouched` field doc, whose first line was re-wrapped and reworded, keeps the same "may change the target" clause.

2. **LOW** — `_lym/landing/summary.md`, "What changes": the description leaves out behaviour this fix round changed.
   - Both no-target-change messages and the revert way forward were reworded, and they apply to the fix path too. The summary only says the review path now appends the way forward.
   - An scp-style push destination is now named as a URL or path rather than a remote.
   - Its package-doc bullet ("names the rule-carrying message, the review-path way forward and the `ln` rule") omits the rewritten fork-discipline lead and the unresolved-remote-change rule now in `doc.go`.

The rest agrees: the two briefs match each other and the summary's brief bullet. Their `git worktree add` and `git remote` clauses match `cluster.go` and `doc.go`. The way-forward strings match in `cluster.go`, `cluster_test.go` and `fix_test.go`.

Tool calls: none.
