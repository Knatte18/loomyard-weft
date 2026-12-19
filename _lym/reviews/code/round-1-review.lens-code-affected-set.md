```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, I checked everything that calls, reads, asserts or documents it.

**Per change, the set and whether it is covered**

1. `clihelp.Execute` / `clihelp.ExecuteIn` now treat nil args as an empty list (`internal/clihelp/exec.go`).
   - Production callers all pass explicit lists, so the summary's claim holds. Covered.
     - `internal/configcli/configcli.go:929`: `[]string{"sync"}`
     - `internal/claudecli/placeaccount.go:55`: `args`, built from a non-nil literal
     - `internal/battencli/cli.go:885`: `[]string{}`
     - `internal/webstercli/reset.go:421`: `[]string{}`
   - Test callers passing nil now get no args instead of the test binary's flags. Behaviour is unchanged for them without flags and fixed with flags. Covered.
     - `internal/loomcli`: `parity_test.go:153` and `:809`, `validateparts_test.go:152`, `cli_test.go:98`, `:276` and `:461`, `wiringfamily_pairhub_test.go:361`, `halt_test.go:498`, `step_test.go:126`
     - `internal/webstercli/fixverify_test.go:112`
   - Tests asserting the new behaviour: none. `internal/clihelp/exec_test.go` passes only explicit lists (lines 50, 66, 122, 157, 171, 203, 236, 302). Not covered, finding 1.
   - Other in-process paths that give cobra nil args without going through `clihelp`: not covered, finding 2.
     - `internal/loomcli/validateprogress_test.go:69` (`cmd.SetArgs(nil)` then `clihelp.RunRoot`); the report names this one.
     - `internal/reedcli/removedetach_test.go:196` (`cmd.SetArgs(nil)` then `cmd.Execute()`).
   - Docs: `docs/overview.md:515-517` describes `Execute(&lt;module&gt;.Command(), out, args)` and `ExecuteIn` without any args semantics, so nothing there is stale. `internal/clihelp` has no `doc.go`. Covered.
   - Rules: `PATTERN-test-only-code` holds, since `inProcessArgs` is reached from production `Execute`. `PATTERN-cli-cobra` is unaffected. Covered.
2. New report `docs/research/git-call-census.md` and its index entry in `docs/research/README.md`.
   - `PATTERN-research-preamble`:
     - The preamble has exactly `date`, `commit`, `by`, `status` and `outcome`, with `date` as `YYYY-MM-DD`, `commit` as hex and status `open`.
     - The index entry has the `- [name](path)` shape, and its outcome opens with "open", matching the report's status.
     - The entry sits under `## speed — test and start time` (README lines 494–599).
     - Covered.
   - The earlier study `test-git-call-sources`: the new report says that study's config and remote-URL lookups are gone. Its index outcome already records that `git-lookups-in-process` cut them, and the new report acts on nothing, so no preamble update is due. Covered.
3. Commit messages (`f94dac9c4`, `528fa1c38`): there is no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is required. The decision record asks for a study, not a bug fix, and no check was loosened. The directive declares no PATTERN changes, and the diff leaves `PATTERN.md` and `pattern/` alone. Covered.

**Findings**

1. MEDIUM, class `design`. `internal/clihelp/exec.go:15-28`: no test pins that `Execute` or `ExecuteIn` with nil args runs the command with no arguments rather than the process's `os.Args`.
   - Evidence: `internal/clihelp/exec_test.go` lines 50, 66, 122, 157, 171, 203, 236 and 302 all pass explicit lists.
   - This is a fixed behaviour that broke before (every nil-args run failed under test-binary flags), and nothing would catch it breaking again.
   - It would take one row in an existing `Execute` test: nil args against a command with `cobra.NoArgs`, or one that records the args it receives.
2. LOW, class `consistency`. `internal/clihelp/exec.go:21-28`: the nil-args defect remains on two direct `SetArgs(nil)` paths that bypass `clihelp`.
   - Commit `528fa1c38`'s message says flags "failed every in-process command run that passed nil", but the fix covers only runs that go through `Execute` and `ExecuteIn`.
   - Evidence: `internal/loomcli/validateprogress_test.go:69` (`cmd.SetArgs(nil)` then `clihelp.RunRoot`) and `internal/reedcli/removedetach_test.go:196` (`cmd.SetArgs(nil)` then `cmd.Execute()`).
   - The first is why three census subtests fail and their git is missing from the report. Passing `[]string{}` at those sites would close both. That is test-only code, and the report's description of the gap is accurate.

No throwaway repositories created.

**Tool calls**

1. `grep` of the README section headings, `internal/clihelp/doc.go` and docs mentioning clihelp: to place the index entry and find docs that describe `Execute`, which the manifest lacked.
2. `grep` for `SetArgs(nil)` across `internal` and `cmd`, plus references to `git-call-census` and `test-git-call-sources`: to find the other nil-args paths and other docs that reference the report, beyond the clihelp caller list.
3. `sed` of `docs/overview.md:512-522` and `internal/reedcli/removedetach_test.go:185-200`: to read the doc that describes `Execute` and the second direct nil-args site, both found by the previous calls.
