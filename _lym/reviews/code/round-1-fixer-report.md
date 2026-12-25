---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

# Fixer report, code review round 1

All four findings are fixed.

## Changes

- **F1** (`653010938`): the `outcome` in `docs/research/csharp-run-trial.md` names `report-subdirectory-anchor` on its first item and `dotnet-gate-several-projects` on its last.
  `f83775ec5` carries the `report-subdirectory-anchor` landing trailer and is an ancestor of HEAD.
- **F2** (`6b9d7a03a`): `errorWord` in `internal/gatecli/failurereport.go` also matches a name that ends in `error`, and its comment says so.
  `TestTierFailedRun` has a new row, `ALocalRunListsAnExceptionLine`.
  Red check: run through `lym gate test --tier 0` against the old pattern, the row failed with `unparsed: nil`; it passes with the new pattern.
  On the fact the finding left unverified: no real pytest run was driven here either.
  The row uses the line `internal/gatecli/trx_test.go:127` holds, so it covers the pattern against that shape of line alone.
  `junitCounter.Unparsed` returns nil (`internal/gatecli/junitcounter.go:163`), so the fallback is what gives such a run its line.
- **F3** (`2737a6412`, `2f654c52f`): `docs/dotnet-hub.md` says the run stops at the first project that fails,
  and that the later ones stay unrun until that project passes and the call is run again.
  The second commit corrects the review's wording, after the self-check found that a rerun alone does not reach them.
- **F4** (`6b9d7a03a`, committed with F2): the comments on `reportLines` and `ReportOutputLine` say the lines were kept outside any test.
  The doc comment of `FailedTests` in `internal/gateslot/runlog.go` used the same old wording for the same lines, and is changed too.

Each commit's `lym gate test --guards` call passed before it.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal, MEDIUM, the F3 sentence in `docs/dotnet-hub.md` implied that a rerun reaches the later projects: fixed (`2f654c52f`).

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
