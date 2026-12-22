```yaml
lens: fix-code-correctness
outcome: reported
```

Task: checking the correctness of the code changed by the F2, F5, F6, F7 and F8 fixes.

no findings

- **F5 (`judgeKey`):** take a set of `creel.tented_slack_daily_bytes=1`. `judgeConfigWrite` refuses the `creel` module before `judgeKey` runs. A confinement key in any other spec would now reach `category != CategoryNone` and be refused by `ruleCategory`, which is stricter than before. An unset takes the same branch. The `yaml` import is still used by `holdsEnvMarker`. The greps the fixer ran show no remaining reference to `ruleConfinement` or `confinesMost` outside the deleted code, and the gate over `internal/sandboxhub` passed.
- **F2 (`TestRevival`):** with the current code, row one unwraps to `claude --resume 's1' --remote-control 'orch-x'` and the filter then gives `claude --resume 's1'`. Row two passes through `Unwrap` unchanged and is filtered. The fixer saw row one fail both with the filter run first and with the unwrap dropped. `revival.go` is restored and is absent from `git diff`.
- **F6, F7 and F8:** these change comments and docs, plus the layout of one literal, so no behaviour changes.

Tool calls: none. No throwaway repository was created.
