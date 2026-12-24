```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed.

no findings

- F1: the new draft line in `actionNoticeLine` formats correctly, and the `ForgottenDraft` row's `lym board set-status` text is still in it. `lym beam autonomy` exists and prints the settlement table.
- F2: a done action older than an hour stays untold, and a failed one of any age reaches the orch and, with `operator_release`, the operator. The two changed rows were seen failing with their condition broken.
- F3: a stop before the job exists is caught by the following `heedStop`, and a later one ends the job.
- F4: `facts` is declared before the new condition. Past the bound the settings are not read and `judge` settles the success as done.
- F5 and F9: the format verbs match their arguments.
- F8: the `hubevents` import is still used, and no test asserts `stopped_by` in the stop output or the old start line.

Tool calls:
- One grep over `internal/beamcli`, the stencils and the test files, to confirm that `lym beam autonomy` exists and that no test asserts the removed `stopped_by` output or the old start line. My context held no search of those for both.
