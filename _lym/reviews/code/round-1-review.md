---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/driftcli/capture_integration_test.go:221
    summary: The failed-capture subtest discards the envelope of lym drift capture, so the verb's refusal of a capture that has already failed (startMainCapture returning FailedCaptureError at cli.go:240-241) is now tested nowhere, and the comment at lines 219-220 describes a refusal the test no longer checks.
    fix: "In internal/driftcli/capture_integration_test.go, subtest \"a capture with the marker absent records failed and its child logs the reason\": change line 221 back to `env := lymRun(t, bin, pair, \"capture\")`. After the ReadCapture check at lines 224-227, add `if !env.OK && !strings.HasPrefix(env.Error, \"drift: the baseline capture ended failed (\"+rec.Reason+\")\") { t.Errorf(\"lym drift capture refused with %q; want it to open with the failed capture's reason %q\", env.Error, rec.Reason) }`. The file already imports strings. This checks only the wiring, since the engine's outcomeCase rows prove the rest of the text. Leave the comment at lines 219-220 as it is: with this check back, it again describes what the subtest checks. Unverified: that the subtest fails when the refusal at cli.go:240-241 is broken. The check runs only on the branch of the race where the verb reads the record already failed, as the removed check did."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/driftcli/check_integration_test.go:127
    summary: The cut drops the only assertion that lym drift check prints its findings (the findings key at cli.go:178). TestCheckResult asserts would_pass, skipped and faults only, and the engine's TestCheck proves the Findings() wording but not that the verb prints it.
    fix: "In internal/driftcli/check_integration_test.go#TestCheck_PrintsTheUnexpectedCell, after the cell check at lines 124-126, add `findings, _ := body[\"findings\"].(string)` and a loop over the fragments `\"profile.txt\"`, `old \"value: old\"` and `new \"value: new\"` (the ones the removed check asserted) that calls `t.Errorf(\"findings = %q; want it to name %s\", findings, want)` for each fragment strings.Contains does not find. Add \"strings\" back to the file's imports. Unverified: that the test fails once the findings key is dropped from checkResult. The old assertion passed with these fragments on main."
---

### [MEDIUM] The verb's refusal of an already-failed capture lost its only test

**Location:** `internal/driftcli/capture_integration_test.go:221`

**Issue:** The record's Method says to keep what only the built verbs show, and its Done when says no rule is left untested.
When the record already reads failed, `startMainCapture` returns `FailedCaptureError(rec)` (`cli.go:240-241`).
Only the built verb reaches that branch, because `startMainCapture` refuses under `go test` (`cli.go:201-203`).
The engine's `outcomeCase` rows (`driftengine/capture_test.go:73-77`) prove the error's text, but not that the verb returns it.
The removed `if !env.OK` check covered this branch whenever the race took it, and nothing has replaced it.
The change description says the engine rows prove "those", which overstates them: they prove the text, not the wiring.
The subtest comment at lines 219-220 still describes the refusal as an outcome, though the test now ignores it.
Three lenses raised this; their findings are merged here.

### [MEDIUM] The printed findings lost their only test

**Location:** `internal/driftcli/check_integration_test.go:127`

**Issue:** The removed loop over `findings` was the only proof that `lym drift check` puts `report.Findings()` in its result (`cli.go:178`).
`TestCheckResult` was widened to keep the printed skip and faults tested, but it leaves out `findings`.
The integration test asserts only `unexpected`.
The engine row "an unexpected cell is listed with case, identity, old and new value" (`driftengine/check_test.go:114-124`) proves the wording, not the key the verb prints.
The record's Done when says no rule is left untested.
Three lenses raised this; their findings are merged here.

## Holistic review

- Focus 1, which removed assertions each test still proves:
  - The skip before Drift-Expect: `TestCheck` row at `driftengine/check_test.go:149`. That row seeds `Record-Write`, the CLI case seeded `Drift-Await`, and both rows come before Drift-Expect under `PastRow` (`check.go:145`).
  - The skip's `would_pass` true: `TestCheckResult` row `AnUnexpectedCellUnderASkipPasses`.
  - The missing-baseline fault naming defer: row at `check_test.go:180`. `CheckBaseline` (`seal.go:98-118`) reads only the baseline directory and the trailer, so the capture record the CLI case kept does not change the rule, as the summary claims.
  - The two no-scratch-capture conditions: `f.captures == 0` in both engine rows.
  - The unexpected-cell `would_pass` false: `AnUnexpectedCellFails`.
  - The reason's wording, exit 1 and "printed nothing": `outcomeCase` rows, plus the shared `commandReport` (`steprun.go:231-247`), which every failed command uses.
  - Gaps: F1 and F2.
- Focus 2, the absent-marker subtest: it still checks what its name says, a failed record and the child logging the reason. The failed state is enforced by `waitFor` through `drift status`. The verb's own failed-capture branch is F1.
- Focus 3: `TestCheckResult` and the trimmed integration flow together prove the report-to-print path for the verdict, the skip, the faults and the unexpected cells. The findings key is F2.
- Focus 4: the anchor test overlaps the check flow only in running `check`, and asserts the directory and env, which are distinct wiring. The amend test holds only CLI refusals. Every helper and constant is still used: `snapshotTree`, `entryCount`, `checkDriftYAML`, `touch`, `lastLogEnvelope`, `writeDriftConfig` and `writeRunStatus`.
- Focus 5: the summary gives 888 lines before and 805 after. I counted the same with `wc -l` over the package's `_test.go` files at the merge base and at HEAD. The net equals the diff's 151 deletions minus 68 insertions.
- Focus 6: the edited headers and doc comments describe the tests as they now stand, apart from the comment F1 names.
- Merge danger: a two-way door and blast radius `driftcli` fit a test-only diff.
- Test economy: the case folds into the existing table, a renamed test is no new top-level test, and no assertion is loosened beyond the removals the fasit asks for.

## Rejected

- code-scope F3 (LOW, the anchor test switches to the existing helpers): the Goal asks to cut the package's tests, and the Done when counts its test lines. Replacing duplicated setup with the package's existing helpers serves that cut and leaves behaviour unchanged.
- code-affected-set LOW, the stale comment at `capture_integration_test.go:219-220`: merged into F1, whose fix makes the comment accurate again.
