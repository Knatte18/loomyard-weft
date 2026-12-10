```yaml
lens: fix-proposal
outcome: reported
```

Findings (fix-proposal lens):

1. **LOW** — `internal/parentdirective/parentdirective_test.go`, doc comment of `TestAsk_LeavesOutOnlyTheRunParentBlock` (F7).
   - The comment still says "It is Directive's non-interactive text less its run-parent block."
   - F7 deleted the only assertion that checked that claim, so the comment now describes a check the test no longer makes.
   - The remaining checks only show that the run-parent line is absent from `Ask`'s text and that the parent name and ban line are present.
   - The test name, "LeavesOutOnlyTheRunParentBlock", also still promises "only".
   - Evidence: the comment sits at lines 65-67 as the fixer read it, and the `strings.Cut` assertion (old lines 91-93) is gone.

2. **LOW** — `internal/loomcli/darnwiring.go`, `entryLabelsError` and its `preflightTableError` branch (F4).
   - No test covers the new `errors.As` branch, so a regression would go unnoticed.
   - If the branch were dropped, `lym board get` failures would again get the wrong way forward "fix the config or model spec it names", and no test would fail.
   - This is a real case the rubric says to flag only when it guards something critical. A wrong way-forward message does not corrupt anything, so I rate it LOW.
   - The second caller of the table build, `internal/shedrecipe/entries_darnwrite.go:82`, returns the error at the Darn-Write spawn. There the way forward "then re-step" carries no config wording and is harmless. I did not read what that caller wraps around the error.

F3, F5, F8, F9 and F10: no findings.
- F3: `bouncer.go:2010-2016` fills `review_base` for the Code-Bouncer when `ReviewBase` is set. With none set it renders `none`, which is the same degradation as in the full rubric. The `{{.review_base}}` marker is allowed by the allowlist, and the red-check showed it renders.
- F5: the added `stencilstore.Read` loop fails with the same error type the table build gets from `conditionalPassage`, so `preflightTableError`'s newer-stencil branch still applies.

Tool calls:
1. `grep` on `internal/shedadapters/bouncer.go` for `ReviewBase`, and on `DarnTable(` callers. I needed to know whether the Code-Bouncer actually supplies `review_base` to the brief, and who else builds the table. Neither was in context.

No throwaway repositories created.
