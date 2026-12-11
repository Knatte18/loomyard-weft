```yaml
lens: fix-proposal
outcome: reported
```

fix-proposal: challenged the proposals behind F1–F5 as carried out. Two LOW findings.

1. **LOW**, `docs/research/typescript-hub-trial.md`, paragraph under the table: "That red-then-green order came from the fixer alone, not from lym's red-first check, which judges only a `bug` run." (F2's proposed wording)
   - **Wrong:** "from the fixer alone" reads as the fixer's own initiative. The `ts` fixer's instructions required it. A reader would conclude that lym asks for no red run on an enhancement, but its fix round does.
   - **Evidence:** the `ts` fixer transcript `267f6d70` holds the "Red-check rule" text "After you add a test, or add, change or move a test…". That is the same rule as in `instruction-fix.md`: "show that the test still fails without the code it covers". Its call is described "Run the new test row against the old comparator".
   - **Change:** say the order came from the fix round's own red-check instruction, not from the red-first gate.

2. **LOW**, `_lym/landing/summary.md`: "The report lists each finding with the slug it is filed under." (left stale by F1's proposal)
   - **Wrong:** F1 moved the report to "was filed" and records that `ts-tier-go-notices` was merged into `tenting-read-fails-closed`. The description still says each finding "is filed under" its slug, which is false for that one: `lym board get ts-tier-go-notices` returned `task: null`.
   - **Change:** "was filed under".

No finding on F3, F4 or F5.

No throwaway repository created.

Tool calls:
- `grep` on the `ts` fixer transcript: my context did not show whether that fixer's prompt held the red-check rule.
