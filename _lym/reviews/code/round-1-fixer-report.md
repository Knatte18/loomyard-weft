---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The empty login file lies in the system temp directory, not in the session directory the fix named: that directory is under lym's temp root, which the policy's lym-temp grant reads and writes, and tenter refuses a start whose grant reaches a trusted route's credential file (tenter v0.13.0 internal/grants/protected.go, AnyAccess; docs/grants-file.md, Protected files), a nested start included when the file exists (cli/command.go, existingProtectedFiles)."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

## What changed

- F1, `internal/tenting/tenting.go`: inside a tent `login_file` takes a new empty file from `emptyLoginFile`.
  The reviewer's unverified premise holds: a nested start reads no credential file (tenter v0.13.0 `docs/nested-starts.md`).
- F1, `internal/tenting/agentpolicy_hub_linux_test.go`: the nested start takes the production `account` again.
  The test runs outside the session, so each session start recreates the empty file in the session's private `/tmp` before nesting.
- F1, `cmd/lym/baretemp_test.go` and `pattern/PATTERN-lym-files.md`: the temp-root rule and its scan admit that one file.
  The commit carries the `Loosened-Check:` trailer for the allowlist entry.
- F2, `docs/research/tent-grants-by-tool-query.md` and `docs/research/README.md`: the outcome names what the bump took.
- F3, `internal/tenting/tenting.go`: a policy declaring `tmpdir` is refused with the outdated-policy way forward.
  `TestForAgent` has the row `ADeclaredTmpdirFailsAsAnOlderPolicy`.
- F4, `_lym/landing/summary.md`: `**Door:** one-way`.
  The description also covers the empty login file and the `tmpdir` refusal, and drops the "Not run here" paragraph.

Commits: `feb76e329` (F1, F3), `7384bf669` (F2), `a66c90df1` (self-check).

Verification: `lym gate test --guards` over `internal/tenting`, `internal/shuttleengine` and `cmd/lym`, and tier1 over `internal/tenting`, passed.
The farm skipped the hub tests of `agentpolicy_hub_linux_test.go` for lack of Landlock, and the gate ran them on this machine.

Red checks:

- `TestForAgent/ADeclaredTmpdirFailsAsAnOlderPolicy` failed with the refusal disabled: no error returned.
- `TestAgentPolicy_CodeATaskSessionStartsWritesTheWorktreeAndNotTheAccount` failed with `login_file` left on the real login inside a tent.
- The same test's `Stat` of the empty file failed with the file removed before `emptyLoginFile` returned.

## Self-check

- fix-code-correctness, LOW, the hub test passed without `ForAgent` making the file: fixed.
- fix-code-consistency, MEDIUM, `internal/shuttleengine/doc.go` omitted `login_file` for a nested start: fixed.
- fix-code-consistency, MEDIUM, the rule and summary lines of `PATTERN-lym-files` contradicted the new exception: fixed.
- fix-code-consistency, LOW, `tenting-dotnet-nuget-denied` preamble and index entry stale: fixed.
- fix-code-consistency, LOW, header of `cmd/lym/baretemp_test.go`: fixed.
- fix-code-consistency, LOW, `AgentConfinement` doc comment: fixed.
- fix-code-consistency, outside its lens, no severity, a `TMPDIR` under lym's temp root would put the login file under a grant:
  disputed, premise false for a session.
  The only non-test-file match for `"TMPDIR` or `TMPDIR=` under `internal` and `cmd` is the test harness, `internal/testkit/testmain/main.go:486`.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
