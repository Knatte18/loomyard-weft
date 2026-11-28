---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The line is added, but it names a replaced filter only for a caller's -run. The proposed isFilterFlag test also holds for -skip, -list and -bench, which the guard step's -run does not replace (guardStepRun, internal/gatecli/tierrun.go, appends only -run). The line is printed after the manual-tier check, so a refused call prints none."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed ./held row does not pin the base+\"/\" guard, since a target without /... is compared by equality alone, so the row is ./held/.... No proposed row pins the match below a directory, so a ./deep/... row over a nested package was added."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed-differently
    reason: "A plain break on ctx.Done() would be flaky: a row whose bound passes has its last poll buffered and the context done at once, and select picks either. The loop takes a buffered poll before it moves on."
---

## Changes

- F1, F3, F4, F5, F6, F7 (`a36972db0`):
  - A narrowed marked call prints one stderr line (`narrowedLine`, `internal/gatecli/only.go`) naming the tests it keeps, the targets that name no marked package and a replaced `-run` with the way forward.
    This is F1, fixed differently as above; `testFlagName` was split out of `isFilterFlag` for it.
  - The refusal and `doc.go` write the way forward as `-- -run '^<its name>$'` (F4), and the refusal says how a target names a package (F5).
  - `doc.go`'s scope paragraph names the marked-key exception (F6), and so does the sibling list of planning refusals.
  - Rows in the marked-key subtest cover the target spellings, `-C`, several targets with one unmatched, the narrowed line and the listing failure with targets (F1, F3, F7).
- F2 (`517188132`): the darn fragment names the tier's own runner args instead of `-run`.
- F8, F10 (`74cb4290e`): `TestWithTimeoutMin` has the cap-boundary row, a row for a first reading past the cap, and a poll loop that fails instead of hanging.
  The first-reading row answers the second half of F8's summary, which its proposed row did not pin.
- F9: `_lym/landing/summary.md`, under Merge danger, says both `timeout_min` settings bound awake time and why the door stays two-way.
  The summary's other sections were updated to match F1, F4 and the new tests. No commit.
- Self-check follow-up (`cd49667df`): the comment in `withOnlyTests` no longer says the caller's filter decides what the guard step runs.

Gate: `lym gate test --tier 0 --tier 1 ./internal/gatecli ./internal/loomcli ./contracts/stencils` passed before the commits, and the marked-key subtest ran.
After the comment change, `lym gate test --tier 0 ./internal/gatecli` passed.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW (the summary's marked-key test bullet was stale): fixed as proposed.
- fix-consistency, LOW (the `withOnlyTests` comment contradicted the replaced `-run`): fixed as proposed.
- fix-proposal: no findings.
- fix-affected-set: no findings.
  It noted, outside the fix's scope, that a marked-key call with no targets and `-- -run X` still replaces the filter without a line.

## Disputed

## Deferred

## Rulings
