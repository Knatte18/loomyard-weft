```yaml
lens: fix-proposal
outcome: reported
```

fix-proposal lens: I challenged the F1–F4 proposals that the fix carried out.

1. **MEDIUM: change description line 66 (`_lym/landing/summary.md`) against the F2 restorations.**
   - The description still says of the reads and wiring family tests: "Each step enters through a `deps` constructor or a `loomCLI` wiring member."
   - Several restored steps do not. They call `pairSlugOf`, `withHubRiskBudget`, `runOwnerVerdict` with a fake identity, and `pullRequestRecordCommitter` directly.
   - F2's proposal asked for steps that enter "as D9 says" (or a `loomcore` move). Restoring the old direct calls meets neither, and the description now states something the code does not do.

2. **LOW: F4 wording on `statusCommitPathspec` in `internal/loomcli/wiring.go`.**
   - The proposed sentence, applied as written, is "It stages the status file and each record that is present, in a fixed order."
   - The function stages nothing. It returns a pathspec (its body is one `return loomcore.StatusCommitPathspec(...)`), and the first line of the same comment says "returns the fabric-sibling pathspec one status commit stages".
   - "It holds the status file and each record that is present" would be correct.

3. **LOW: doc comments made stale by the F2 `RiskBudgetFollowsTheTaskChange` step.**
   - The `wiringfamily_pairbudget_test.go` header says "They run in order on the pair hub copy the test hands them." `wiringRiskBudgetFollowsTheChange` in that file takes its own copy through `wiringPairHub`.
   - The `TestWiring_SeamsReadConfigAndRecordsOverAPairHub` doc comment says "The steps run in order on one copy" and names only the owner verdict step as taking its own hub.

4. **LOW: F1 outcome in `report.md` and `docs/research/README.md`.**
   - "before these last cuts" has no antecedent. The sentences the rewrite replaced were the earlier cuts, and the text now names only one set.
   - "before the hub templates were shared, the queue and parent push flows cut and the rules moved" would say what 15,788 was measured before.

I found no case where F3's proposal is wrong. For F1, nothing I searched depends on the dropped figures: `test-git-call-sources.md:217` states its own 16,334 and 15,587.

Tool calls (3), none of which created a throwaway repository:
- `grep` for `PATTERN-research-preamble` and for hub-copy call sites in the loomcli tests, because neither was in context.
- `sed` of `wiring.go` lines 98-160, because only the first lines of `statusCommitPathspec` were in context.
- `grep` for the dropped figures and task names across `docs`, `cmd` and `internal`, plus an attempted read of the pattern's background file (not found at that path), because neither was in context.
