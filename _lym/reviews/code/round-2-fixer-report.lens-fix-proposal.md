```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposed edit to the scribe section of `_lym/landing/summary.md`, carried out as proposed.

no findings

- The proposed wording holds. `OperatorLaunch` has one caller, `runOperatorSession` (`internal/claudecli/machine.go:223`), reached only from `login` and `run`, so naming those two verbs as left out is complete for that path.
- The launch, resume and open lines set the variable through `noScribeReminderEnvKey` (`command.go:436`, `610`, `749`), which agrees with "every agent session lym launches or resumes".

Tool calls:
- One grep for other `claude` spawn sites and uses of the reminder variable: my context did not list them, and a further unexempted session kind would have made the new heading wrong.
