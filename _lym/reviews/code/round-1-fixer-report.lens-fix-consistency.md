```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the fix change set.

1. **LOW** — `_lym/landing/summary.md`, the new bullet "A kept reading's machine can outlive a fabric config change until one of its two refs moves": the sibling bullet under Design decisions still says the opposite.
   - It reads "Both answers are functions of the commits their refs name, so a cache keyed by those SHAs is never stale and needs no file watching or timeout."
   - F7's premise, and the new `keptCodeTips` comment, say the code-tip reading's machine is not purely such a function and can go stale.
   - The intro's "None of these answers changes while the refs they read stay where they are" makes the same unqualified claim.
   - The "never stale" sentence needs to except the machine.

2. **LOW** — `internal/fabricengine/doc.go`, the added sentence "A reading's machine also depends on the fabric config, which a kept reading follows only once a ref moves": the sentence two lines above still says "Each is a function of the commits its refs name".
   - The `keptCodeTips` comment was narrowed to "tip, time and missing verdict", but this twin was only appended to, not narrowed.
   - The two sit close enough that a reader can reconcile them, so this is wording only.

The rest of the change set agrees with its surroundings, going by what the context shows:
- the `CommitContains`/`HeadContains` docs and the `blobread.go` file header;
- the `warpforward.go` comments after the second HEAD read was dropped;
- the added `OriginCodeTip` doc line;
- the test file header;
- the Tests section of the summary.

Tool calls: none.
