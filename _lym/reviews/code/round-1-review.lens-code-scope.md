```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points of the decision record's `## Goal`.

**Decisions**
- G1 — close the `--git-dir` gap by option 1: resolve `--git-dir` and `--work-tree` paths and let calls into fork-made repositories pass. No change builds it, and none should: the diff takes option 2, and the goal asks for only one option.
- G2 — close the gap by option 2: keep counting these calls, and state `git -C <dir>` in both fork prompts and in the audit's error. Built by C1, C2 and C3; C4 to C6 are edits those changes force. Partly built: see F1.
- `Added after Discussion` entries: none.

**Changes**
- C1 — `internal/burlerengine/cluster.go`: the new `repositoryApart` field, `parseGitInvocation` setting it, and the new `describeGitDirectory` case naming `git -C <dir>`. Traces to G2, the audit's error.
- C2 — `contracts/stencils/burler/burler-cluster-fan.md`: the sentence "Reach a throwaway repository only through `git -C`". Traces to G2, first fork prompt.
- C3 — `contracts/stencils/burler/burler-fix-self-check.md` lines 68-70: the same sentence. Traces to G2, second fork prompt.
- C4 — `describeGitDirectory`'s `!dirKnown` wording drops `--git-dir` and `--work-tree`. Forced by C1, since that case now takes those calls.
- C5 — the `mutatingGitCommands` comment in `cluster.go` and `internal/burlerengine/doc.go` lines 293-294. Docs C1 makes stale, so forced.
- C6 — the new row in `cluster_test.go`, lines 325-341. The test C1 needs, so forced.

No change is unrequested scope, and no commit carries a `Pattern-Departure:` trailer.

**Findings**

F1
- Severity: MEDIUM
- Class: scope
- Location: `internal/burlerengine/cluster.go` `pushMutates` (lines 359-397) and `recordRemote` (lines 446-447)
- Summary: G2 asks the audit's error to name `git -C`, but only the `ruleOutsideCreated` path does.
  - A `git push` under `--git-dir` or `--work-tree` has no known directory, so `rootOf` returns no root.
    The push is then counted as `rulePushToRemoteOutside`, `rulePushToPathOutside`, `rulePushNoDestination` or `rulePushSetsUpstreamOutside`.
  - `found.directory` is filled only for `ruleOutsideCreated` (lines 255-256), so none of these errors names `git -C`.
    `rulePushToRemoteOutside` says the fork did not point the remote into its own repository, which is false when it did.
  - A `git remote` change under `--git-dir` sets `rulePushAfterUnknownRemoteChange`, worded "in a directory the audit cannot resolve".
    That is the wording C4 removed from the `--git-dir` case.
- Evidence: `cluster.go` lines 115-120, 255-256, 359-397 and 446-447. The decision record's `## Goal` names "the audit's error" with no limit to one rule.

Tool calls: none; my context held everything this lens needed.

Throwaway repositories created: none.
