```yaml
lens: fix-affected-set
outcome: reported
```

Task: affected-set lens. I reran the searches for F2 and F4, the findings whose premise is a set.

**Finding 1: MEDIUM.** The claim F4 corrected was left in `pattern/PATTERN-fabric-core.md:73-74`.
- The text reads "`internal/fabricengine` holds one test per action kind and one seam test per flow shape, each over real repositories."
- This is the same claim F4 corrected in `doc.go` and the `builderbudget_test.go` header. The review says the tree does not hold that shape.
- The fixer's own change description says the cut is far smaller than that shape.
- This diff added the two lines right below it (`PATTERN-fabric-core.md:76-79`), so the file is in the change set. The fix leaves it contradicting the corrected `doc.go`.
- `builderbudget_test.go:142` is the failure-message string "extend the engine's existing test of the action kind or flow shape". It sets no claim about tree shape, so it is fine.

**F2 (deleted test name):** covered.
- Outside `_lym` and `.lym`, the only other hit for `TestCleanup_ProtectsPrimaryWeftBranchAfterCheckout` is `docs/benchmarks/test-redundancy.md:794`. That file is a measurement report, so the stale name there is exempt.
- I checked no other file outside `_lym` and `.lym` for the name. The grep output was truncated, so I relied on the preview and did not read the rest of the saved output. The preview showed two hits, the benchmark and a plandag research table.

**F1, F5, F6:** not checked as sets. Their premises are single sites.

Tool calls:
1. `grep` for the deleted test name across the repo. I needed to find every citing document.
2. `grep` for "one per action kind" and "flow shape" in `.go` and `.md` files. I needed every site making the F4 claim.
3. `sed` of `PATTERN-fabric-core.md` lines 70-82, plus its diff against `93abeda3`. My context lacked this file.
