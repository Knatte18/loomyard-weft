---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Applied the proposed refusal check and added one assertion it lacks: a successful envelope whose capture state reads failed is an error. The proposed check runs only when the envelope is a refusal, so it passes with the refusal at cli.go:240-241 removed."
  - id: F2
    disposition: fixed
---

# Fixer report, code review round 1

## Changes

- F1 (`4b50af7fa`), `internal/driftcli/capture_integration_test.go`: the failed-capture subtest reads the `lym drift capture` envelope again.
  A refusal must open with the failed record's reason.
  A success that prints state `failed` is an error (marked fixed differently).
  Proposed change not made as written: none of it was dropped, and the success-side assertion was added to it.
- F2 (`c92f0698a`), `internal/driftcli/check_integration_test.go`: the check test asserts the three `findings` fragments, and imports `strings` again.
- Self-check (`22bac5dde`): the test's file header and doc comment name the printed findings.
- `_lym/landing/summary.md`: names the two restored checks and updates the after line count to 818.
  `lym loom validate-description` passes.

### The reviewer's unverified facts

- F1, the test fails when the refusal is broken: confirmed only on the branch where the verb reads the record already failed.
- F2, the test fails without the `findings` key: confirmed.

### Red checks (tier1, `./internal/driftcli`)

- `TestCheck_PrintsTheUnexpectedCell`, with `"findings"` removed from `checkResult`: failed with `findings = ""` for all three fragments.
- `TestCapture_OutlivesCaller/a_capture_with_the_marker_absent…`, with the refusal's error replaced by `broken refusal`: failed on the refusal's prefix.
- The same subtest, with the refusal removed: failed with `succeeded with map[pid:3808 state:failed]`.

Both F1 red checks also had a temporary `time.Sleep` before `ReadCapture` in `startMainCapture`, which forces the already-failed branch.
In an unmodified run, the F1 assertions catch a broken or removed refusal only when the race takes that branch.
All breaks are restored, and `cli.go` is unchanged.

### Gate

- `lym gate test --guards ./internal/driftcli` passed before the F1 and F2 commits and again before the self-check commit.
- `lym gate test --tier 1 ./internal/driftcli` passed, 29 of 29, on the restored code before the F1 and F2 commits.
  The later self-check commit changes comments only.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, the check test's comments omit the printed findings: fixed as proposed.
- fix-proposal, LOW, the same finding: merged with the one above, fixed.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
