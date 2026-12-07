```yaml
lens: code-affected-set
outcome: reported
```

## Affected set per change

- **`SummaryWriter.Underlying`** (`internal/output/summarywriter.go:60`): its one caller is `clihelp.TerminalWriter` (`readable.go:67`). It has no direct test; `TestOperatorVerbs_RegisterLoginAndRunOnAnAccount` reaches it. No doc names it. Covered.
- **`clihelp.TerminalWriter`** (`internal/clihelp/readable.go:65`): its one caller is `claudecli.runOperatorSession` (`machine.go:227`). The `clihelp` package doc in `exec.go` (the package has no `doc.go`) now states the rule. Covered.
  - `docs/overview.md:488-494` describes the readable summary and `UseReadableOutput` and says nothing about the writers child processes get, so nothing there is left wrong.
  - `pattern/PATTERN-cli-cobra.md:37-39` describes `--envelope` and the summary. Nothing there is left wrong.
- **`runOperatorSession`: the child's stdout is now the terminal.** Both verbs reach it: `loginCmd` and `runCmd`.
  - Docs: `internal/claudecli/doc.go` is updated in the diff. `docs/overview.md:376` (the desktop launcher runs `lym claude login <n>`) and `docs/area-contract.md:79` (running `lym claude login` in the area shell) both say the verb runs in a terminal, which now holds true.
  - Test: `operator_test.go` gains a step. Covered.
  - Other interactive children that verbs start: `configengine.DefaultEditor` (`edit.go:63`), `reedcli.runAttachChild` (`attach.go:163`), `areacli/attach.go:136` and `areacli/session.go:83` all wire `os.Stdout`/`os.Stdin` directly. None of them gets the summary writer, so no other verb is left wrong.
- **Research preamble and index outcome** (`docs/research/area-outside-needs-survey.md:9`, `docs/research/README.md:324`): status stays `open`, and the index outcome opens with `open;`, as `PATTERN-research-preamble` requires. The rest of the report is unchanged. Covered.
- **Commit messages:**
  - The `Root-Cause:` trailer names the defect the diff removes: `cmd.OutOrStdout()` is the `SummaryWriter`, so exec gave Claude a pipe.
  - No `Pattern-Departure:` or `Loosened-Check:` trailer is needed.
  - The directive declares no PATTERN change.
- **New test support `openTerminal`** (`internal/claudecli/terminal_linux_test.go`, `terminal_other_test.go`): checked against `PATTERN-test-isolation` and `PATTERN-test-speed`. Not covered; see findings 1 and 2.

## Findings

1. **BLOCKING · design · `internal/claudecli/terminal_linux_test.go:21-42`**
   - **Summary:** The pseudo-terminal opener duplicates per package the `/dev/ptmx` harness in `internal/reedengine`, which breaks `PATTERN-test-isolation`'s shared-support rule.
   - **Evidence:**
     - `pattern/PATTERN-test-isolation.md:179-181` says "Test support used by two or more packages lives in one kit package under `internal/testkit/<kit>/` … It is never duplicated per package".
     - `internal/reedengine/attachgeometry_integration_test.go:63-77` already holds the same steps: open `/dev/ptmx`, clear `TIOCSPTLCK`, read `TIOCGPTN`, open `/dev/pts/<n>`.
   - **Fix:** Move the opener (and its non-Linux counterpart) into one kit under `internal/testkit/`, and have both packages call it.
2. **BLOCKING · design · `internal/claudecli/terminal_other_test.go:12-16`**
   - **Summary:** On every OS but Linux, the new step skips the whole test by design, which breaks `PATTERN-test-speed`'s "No test skips by design".
   - **Detail:** The skip names no prerequisite the host lacks: pseudo-terminals exist on the other Unixes, and this is the test's own choice to open one only on Linux. As a result, `TestOperatorVerbs_RegisterLoginAndRunOnAnAccount` reports SKIP after its earlier steps passed.
   - **Evidence:** `pattern/PATTERN-test-speed.md`, section "No test skips by design": "A table row or subtest bound to one OS is not generated on another … A skip that remains names a prerequisite the host lacks".
   - **Fix:** Pass over the terminal step on platforms where the opener is not built, without calling `t.Skip`. Alternatively, move the step into a test in a Linux-only file.

Tool calls:
1. grep of `*.md` and `*.go` for `SummaryWriter`, readable summary, `UseReadableOutput`, `TerminalWriter` and `Underlying()`: to find docs and callers of the changed symbols outside the manifest.
2. grep of `pattern/PATTERN-cli-cobra.md`, `docs/overview.md` and `docs/*.md` for the readable summary and `claude login`/`run`: to find rule and doc text describing the changed behaviour.
3. Read of `docs/overview.md:480-495`: to read the readable-summary paragraph the first grep pointed to.
4. grep of `docs/overview.md` for login and interactive mentions: to check whether the overview describes what the login verb hands Claude.
5. ls and grep for the package docs of `clihelp` and `output`: to check where the changed package doc lives against `PATTERN-code-conventions`.

I created no throwaway repositories.
