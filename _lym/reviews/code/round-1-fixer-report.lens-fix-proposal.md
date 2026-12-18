```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the review proposals that the fix applied.

1. **LOW: `contracts/stencils/stencils.go`, `LoomFragmentCardClaims` doc comment (F7).** "Each text that writes or reviews plan cards includes it by name" claims more than the code holds.
   - The only includers are `loom-block-plan-cards.md:77` and `loom-rubric-plan-review.md:153`.
   - `webster-template-plan-fix.md` edits plan cards ("Edit only the cards the findings name") and includes neither. It points at the plan spec for the card format.
   - A wording the includes support: "The plan-writing block and the plan review rubric include it by name", or "The prompts that write a plan and the rubric that reviews one include it by name".

2. **LOW: `contracts/specs/loom-final-summary-spec.md`, `## Format and validation` (F3).** The new sentence states the title cap twice: "refuse a title of more than 72 characters (a title is at most 72 characters)". The parenthesis adds nothing and should be deleted. The phrase row for "at most 72 characters" in `jobtexts_test.go` only fails that phrase outside its owner, going by the code comment on `jobPhraseRows`, so the spec does not need to hold it.

I built no failing case for the proposals behind F1, F2, F4, F6 or F8. F5 was fixed differently, so it is outside this lens.

Tool calls:
- One `grep`/`sed` call: read the includers of the three fragments, the head of `webster-template-plan-fix.md` and `boardcli/picklists.go`'s hub resolver. My context had none of them. The `boardcli` resolver is not a third copy of `HubOfCwd`.

I created no throwaway repositories.
