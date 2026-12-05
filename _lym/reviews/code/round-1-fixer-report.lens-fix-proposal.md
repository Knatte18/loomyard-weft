```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F1 split in `contracts/stencils/darn/darn-fragment-report.md`, the only finding fixed as proposed.

No findings.

I built three cases against the new text and none broke it:
- **Body names no runner and the program needs a rule lifted.** The program cannot run under every standing rule, so it falls into the rule-conflict branch, which still names the rule and asks the parent. The two branches do not overlap.
- **No parent.** The no-runner branch says to run the program from the writer's own pane under every standing rule and to name that choice in the report and change description. The rule-conflict branch is unchanged, so it still ends at "the standing rule wins".
- **Operator named as runner.** This is the last paragraph's case and sits after both branches. The no-runner text ("The body may name no runner") does not capture it, and "ask your parent the same way" still has the antecedent it had before.

The review's `fix` text also holds up against the file. Its quoted sentence matched line 19 exactly, and the no-runner branch uses the same `lym creel post --parent --expect-reply "<text>"` call.

I made no further tool calls and created no throwaway repositories.
