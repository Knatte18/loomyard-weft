```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the reviewer's proposals as the fixer carried them out.

**1. MEDIUM: F7 wording in `contracts/stencils/gatefix/gatefix-body-darn.md:32` and `contracts/stencils/webster/webster-body-verify-fix.md:44`**

The new tail, "and do not chase it: fix only the listed failures, then write your reply", contradicts the condition that opens the same bullet. Only a failure the report does not list *and* your own edits did not cause is "not yours to fix".

- **Case:** the wider `{{.fix_gate}}` call reports two unlisted failures, one pre-existing and one in another test that the fixer's edit broke.
- **What goes wrong:** the pre-existing one triggers the bullet, and "fix only the listed failures, then write your reply" tells the fixer to leave its own regression, which is unlisted. The gate's rerun then fails on it.
- **Suggested wording:** scope the clause, for example "do not chase it: fix the listed failures and any your edits caused, then write your reply".

**2. LOW: F4 wording in `internal/gateslot/template.yaml:31`**

"Inside a hub comments lints from the merge base with the pair's parent branch, and from HEAD otherwise" was carried out as proposed, but is stale after F2 in the same change set.

- `commentLintBase` now takes the merge base with the merge record's `MergedTip` first and the parent branch only as a fallback. The updated `internal/gatecli/doc.go` Lint steps text says so.
- After a parent merge where the local parent ref lags, the template names a different base from the one used.
- "Inside a hub ... from HEAD otherwise" also misses the in-hub worktree with no parent (the prime), which lints from HEAD.

I found no breaking case for the other proposals carried out (F1, F2, F3, F6, F8). For F2, `VerifyMergeBase` is wired to `taskMergeBase` (`internal/loomcli/wiring.go:843`, `internal/loomcli/darnwiring.go:265`), so the key's new base matches the gate's. I did not run repo-wide import guard tests for `gatecli`'s new direct imports of `landingshed` and `loomengine`. My grep showed no allowlist naming `gatecli`, and both packages were already among its transitive dependencies.

Tool calls (1 of 6):
- One grep over import-enforcement tests, "against HEAD" text and `VerifyMergeBase` wiring: my context lacked the guard tests and the darn gate's base wiring in `wiring.go`.

I created no throwaway repositories and made no commits.
