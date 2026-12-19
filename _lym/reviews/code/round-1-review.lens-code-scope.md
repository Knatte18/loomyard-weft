```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the decision that asks for it (code-scope lens).

**Decisions (the answer key is a decision record alone)**
- G1, the board entry's `## Goal`: find why `TestSmokeSelvage/SurvivesCtrlCAtIdlePromptAndKillsOnlyAForegroundJob` fails on a first run, and fix the test or the code so no landing pays a rerun.
  - Built by C1 and C2.
- A1, the "Added after Discussion" entry (parent, 2026-12-19), "No test seam: the Ctrl-C smoke flake is a scheduling race". It asks for a change to the test only, in two parts, and for no red-first test.
  - A1a, retype the survival line until the shell answers: built by C1.
  - A1b, wait for `pane_current_command` to show the job before the second Ctrl-C: built by C2.
  - Test only: the diff touches `internal/reedcli/smoke_selvage_keepalive_test.go` alone, so this part holds.
  - No red-first test: the diff adds no test, which matches.

**Changes in the diff**
- C1, `smoke_selvage_keepalive_test.go:167-179`: the single `sendKeysLine` plus `pollPaneContains` becomes a retype loop. Each pass waits 2s with `paneEventuallyContains`, inside an overall 10s deadline, and fails with the last capture. Traces to G1 and A1a.
- C2, `smoke_selvage_keepalive_test.go:190-216`: new `jobOwnsForeground`, which reads `#{pane_current_command}` and compares it with the first word of `smokeReapLaunchCmd()`. The PID collection now runs only once that check passes. Traces to G1 and A1b.
- C3, `smoke_selvage_keepalive_test.go:193-199`: on Windows, `jobOwnsForeground` returns true, with a comment saying why. A1b's foreground-name check cannot tell the job's pwsh from Selvage's own pwsh, so C2 forces this edit. It is not unrequested scope.
- C4, `smoke_selvage_keepalive_test.go:208, 221`: `deadline :=` becomes `deadline =` because C1 now declares the variable earlier, and the failure message adds "owning the foreground". C1 and C2 force both edits.

**Findings**
None. Every change traces to G1 or A1, or is forced by a change that does. Every decision is built by at least one change. No `Pattern-Departure:` trailer is needed.

Tool calls: none. Everything the trace needed was already in the inherited context.
