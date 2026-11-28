```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the change set. I checked whether each set-based finding's fix covers every member of its set.

**Findings left unchecked:** none. The set-based ones (F1–F14, where the premise is a set) were checked by search or from context.

**Findings**

1. **MEDIUM**: `githubOrigin` in `internal/loomcli/finalize_queue_integration_test.go` (F2).
   - The fix still hand-writes `PullRequest.Origin`, a seam that loomcli's own wiring answers in production from the pair's origin URL and parent tips. That puts it in F2's set ("hand-write seams that other modules answer in production"), although F2 named only `Mode`, `LandBlockers` and `ParentOwner`.
   - Evidence: lines 250–251 assign `PullRequest.API` and `PullRequest.Origin`. The `API` one is the `prkit` fake for GitHub; the `Origin` closure returns a made-up `landingshed.Origin`.
   - The fix added a new use of it (the `AMemberGitHubsRulesSendThroughAPullRequest` row) and routed the trail, record and leader rows through it.
   - If no state-based way exists (go-git reads `remote.origin.url` from the config the whole hub shares), the report should say so rather than leave F2 looking complete.

2. **LOW**: the new F6 rows in `TestFinalizeQueue_LandsABatch` do not cover "a chain shorter than two".
   - F6's summary lists it, and its fix asks for "two runs whose work conflicts". The `AMemberConflictingWithTheChain…` and `AMemberWhoseWorkTheChainHolds…` rows both use three runs (`one`, `two`, `three`), so the chain always has two commits.
   - No row reaches `if len(chain.Commits) < 2 { return false, nil }` in `internal/landingshed/finalize_batch.go`, so removing that line fails no test in this table.

**Sets covered in full**
- F1: the leader's step 1d and `judgeMember`.
- F3: the two fixer and fix-review `freeLock` sites are covered. The other `freeLock` sites precede conflict sessions, where the work cannot land through a chain.
- F4: both `landed` writers use `SetLanded`.
- F5 and F11: no other statement of the removed flow or of the flaky or failure-record rule was left stale.
- F7 and F8: each listed behaviour has a row.
- F9: both `originTargets` callers.
- F10: both production `ParentHolds` fills.
- F12 and F13: no other cache list or package tree turned up.
- F14: no other fake-session row in that table is left unnamed.

**Tool calls**
1. grep for `freeLock`, `SetOutcome`/`SetLanded`, `ParentHolds` fills and `originTargets` callers: my context lacked a repository-wide caller list.
2. grep of contracts, docs, patterns and `internal` for the removed flow's wording (F5): those files were not all in context.
3. grep for flaky and failure-record statements (F11): same reason.
4. grep of the queue test file for replaced seams (F2): needed the full list after the edits.
5. grep for cache lists and package-tree lines (F12, F13): not in context.
6. `sed` read of `docs/overview.md:1396-1412` (F5): that paragraph was not in context.
