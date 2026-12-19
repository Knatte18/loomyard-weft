---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/reedcli/smoke_selvage_keepalive_test.go:171
    summary: The survival retype loop cannot recover when a discarded prefix ends between the two double quotes of the typed line, because every retype adds an even number of quotes and bash stays in its open-quote continuation, so the subtest fails at the deadline with Selvage alive.
    fix: "In internal/reedcli/smoke_selvage_keepalive_test.go, change the typed survival line at line 171 from `echo SURVI\"\"VED` to `echo SURVI\\VED`, so that no lost prefix can leave the shell waiting for more input (a cut before or after the backslash runs a bare VED or \\VED, which only prints a not-found error). The pane still shows SURVIVED only from echo's output, since the typed text reads SURVI\\VED. Reword the comment at line 166 so that the backslash, not the quotes, keeps the typed text from containing the output it waits for."
---

### [LOW] The retype loop never recovers from an open double quote

**Location:** `internal/reedcli/smoke_selvage_keepalive_test.go:171`

**Issue:** The comment at lines 167-168 allows that a key reaching the shell during its Ctrl-C handling can be discarded, and the loop retypes `echo SURVI""VED` until the shell answers.
The commit's Root-Cause names only a lost first key, and for that case the loop is correct: `cho SURVI""VED` prints a not-found line without `SURVIVED`, and the next copy answers.
A lost prefix that ends between the two quotes leaves `"VED` on the line, so bash opens a double quote and shows its continuation prompt.
Each retyped copy holds two quotes, so the quote count stays odd, no copy ever runs, and the loop fails at the deadline even though Selvage survived.
The failure is informative, because the capture shows the continuation prompts, so no false pass results.
The case needs a loss of several bytes in one place, which nothing in the range shows happening, so this is a residual flake path and not a regression.

## Holistic review

- Scope against the amended entry: the record's added Decision asks for a test-only change that retypes the survival line and waits for `#{pane_current_command}` to show the job before the second Ctrl-C.
  The diff makes both changes and touches only `internal/reedcli/smoke_selvage_keepalive_test.go`.
  The decision also waives a red-first test, so its absence is no finding.
- Foreground wait on POSIX: tmux reads the pane's foreground process group leader.
  After the forked child takes the foreground and before it execs, that leader still reads as the shell's name.
  It reads `sleep` only once `sleep 300` has exec'd, at which point SIGINT has its default action.
  So the equality with `strings.Fields(smokeReapLaunchCmd())[0]` guarantees that the second Ctrl-C reaches the exec'd job.
  `jobPIDs` then holds the job's pid, which the child keeps through exec, and nothing that was in `before`.
- Windows: `jobOwnsForeground` returns true at once, so the loop is the pre-change loop that waits for any new descendant.
  The comment's reason matches `smokeReapLaunchCmd`'s Windows branch, which launches pwsh.
- Late answers: lines left queued after a slow answer are `echo` builtins that fork nothing.
  Bash reads them in order before `sleep 300`, so they disturb neither the `before` baseline nor the foreground wait.
- Root-Cause trailer: it names a defect in the test that the diff removes, keys typed before the shell could act on them, with two concrete instances.
  The flake records in c01609a3d and d14247705 name only the failing subtest, so nothing in the repository confirms or contradicts the `cho` observation.
  The rubric asks for no figure here.
- Loosened checks: the survival assertion still needs the shell to answer a command typed after Ctrl-C within the same overall deadline, and a dead shell never answers.
  The doc comments and the file header still describe what the subtest checks.
- Driven: `lym gate test --tier 2 ./internal/reedcli -- -run '^(TestSmokeSelvage)$'` passed on this branch's tree on farm host septim, with all three subtests green.
  The change description's to-check-by-hand line already names the subtest as unrun, so the changed-tests-left-unrun bullet raises nothing.
- Merge danger: the change is test-only, so `two-way` and the `reedcli` blast radius hold.

## Rejected

- code-affected-set NIT: the doc of `smokeReapLaunchCmd` does not state that its first word names the foreground process. The doc already names the exact POSIX command, `sleep 300`, and a wrapper change would fail with a message naming the foreground wait, so the claimed hidden contract is visible where it is set.
- Handler consideration: the retype loop's overall wait can run about two seconds past the 10s its failure message names. The overshoot is too small to change what the message tells a reader.
