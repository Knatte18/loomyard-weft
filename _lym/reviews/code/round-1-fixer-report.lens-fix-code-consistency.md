```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the F3, F4 and F5 change set for sibling agreement (fix-code-consistency lens).

Sets checked:
- F5: no other `remoteHost(` message or reference remains under `internal`, `pattern` or `docs` (grep output above).
- F3 summary text: no other "refused at once" wording refers to the host-wait refusal. The remaining hits concern unrelated features.
- F3 `Wait` callers: the `hostwait_test.go` rows that pass a probe (the table at line 218) use a fake clock that moves only on `Sleep`. A probe takes zero fake time there, so `wantWaited` is unchanged and the rows still hold.

Findings:
- LOW: `internal/hostwait/hostwait.go` `Gate.Wait` doc comment (the lines above `func (g Gate) Wait`). It still says only "returns how long it waited". It does not say that `waited` now includes the time of each unanswered probe, and the limit check counts that time. The doc comment is the contract for the changed behaviour, so it is now stale. Evidence: the added `waited += g.Now().Sub(probeStarted)` line, with no matching line in the doc.
- LOW: no test pins the new probe-time accounting. The probe table in `internal/hostwait/hostwait_test.go` (around line 218) has no row where the probe advances the fake clock. Dropping the `waited += ...` line would pass every test. This breaks the limit check, but it loses no data and corrupts no state, so I rate it LOW under the rubric's single-case rule.

Findings whose set I did not check: none.

Throwaway repositories created: none.

Tool calls made (2):
1. grep for `remoteHost(` and "refused at once" across `internal`, `pattern` and `docs`. My context did not hold a repository-wide search for either phrase.
2. grep for `waited`, `probeDeadline` and `keep-warm` in `internal/hostwait` and `pattern`. My context did not show the `Wait` callers and tests outside `hostwait.go`.
