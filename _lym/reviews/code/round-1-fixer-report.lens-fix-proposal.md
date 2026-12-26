```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals (F1, F2, F3) that the fix carried out as proposed.

**MEDIUM: `_lym/landing/summary.md` still describes the behaviour F1 removed.**
The F1 proposal listed the code, stencil and research texts to change but left out the change description, and the fix did not edit it.
It is now wrong in these places:
- Line 4 says the prompt "leaves out three passages"; it now leaves out two.
- Line 9, the table row "Rule on gate measurement calls | the run writes no report, …", describes behaviour that no longer exists.
- Lines 17-19 give "After" word counts that subtract the measurement passage for the ordinary Go change and the bug, and possibly for the study. They need correcting or dropping.
- Lines 27-30 ("A study keeps the measurement rule", "Unknown means keep. The measurement rule also stays when …") describe a conditional rule that no longer exists. The `.NET` sentence at line 31 still holds.
- Line 32 says an entry labelled only as a change, with no `gate` label, "gets no measurement rule". It now gets the rule. Line 33, on test rules, still holds.

An edit there needs `lym loom validate-description` afterwards.

I found nothing else wrong with the F1, F2 or F3 proposals. Removing `measurementsStencil` from `ConditionalPassageStencils` does not weaken the pre-run check at `internal/loomcli/darnwiring.go` (`PreflightStencils`), because every table build now reads that fragment.

Throwaway repositories created: none.

Tool calls:
1. `sed` of `internal/loomcli/darnwiring.go` around `ConditionalPassageStencils`, with a grep of `_lym/landing/summary.md`. My context had neither the loop that consumes the list nor the change description.
2. Read of `_lym/landing/summary.md`. My context lacked its full text.
