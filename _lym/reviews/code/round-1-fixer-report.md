---
dispositions:
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: The proposed `preflightTableError(err)` on a failed fragment read would append "fix the config or model spec it names", which fixes nothing about a missing stencil file; the loop wraps the read error plainly as "read the darn writer's conditional stencil" instead, and a newer stencil's error keeps its own way forward.
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
---

F1, F2 and F6 are `decision`-class findings held by the parent; this report leaves them out.

## Changes

Each fix is its own commit, except F4 and F5, which share `internal/loomcli/darnwiring.go` and form one group.

- F3: `contracts/stencils/loom/loom-rubric-code-review-brief.md` now carries the review range (`git diff {{.review_base}}..HEAD`, merges through `git show --remerge-diff`) and the Rulings rule.
  Its banner names the review base as a second marker.
  `contracts/stencils/rubric_test.go` `TestLoomRubrics` expects the range in both code-review rubrics.
  Red-checked: with the range line removed from the brief, `TestLoomRubrics/loom-rubric-code-review-brief` failed at `rubric_test.go:105`.
- F4: the labels read error in `wireDarn` ends in its own way forward (`check that \`lym board get <slug>\` reads the run's entry, then re-step`).
  It is typed as `entryLabelsError`, and `preflightTableError` leaves it as it is, as it does a `NewerBoardCopyError`.
  The review's unverified fact, whether `lym board get` is allowed in the receiving agent's settings, was not read.
  The way forward names the command as a check the operator makes.
  Red-checked: with the `errors.As(err, &labels)` branch disabled, the new row of the Preflight way-forward test in `wiring_darn_test.go` failed on the config clause and on two ways forward.
  Added as a row of the existing table, not a new test.
- F5: `darnengine.ConditionalPassageStencils()` exports the two conditional fragment names, and `PreflightStencils` reads each through `stencilstore.Read` after `CheckMarkers`.
  Fixed differently, see the report's frontmatter.
  Red-checked: with the loop emptied, the new subtest "the wired stencils check refuses a conditional fragment that is missing though no run reads it yet" failed with a nil error.
- F7: deleted the `strings.Cut` head-equality assertion from `TestAsk_LeavesOutOnlyTheRunParentBlock`.
  Its doc comment now says what the test still checks.
  The assertion removed derived its expectation from `Directive`; no check was loosened that another does not hold, so no `Loosened-Check` trailer.
- F8: removed the `includeGitInstructions` assertion and its doc line from `TestPrepare_AdvisorAndContextCapReachSettings`.
  The settings golden carries the key in every combination.
  Not red-checked against the golden: the golden test was not run with the field dropped from `settingsDoc`, so that it still fails stays as the review left it, unverified.
- F9: `HandBack`'s doc comment says "output file".
- F10: the `hubLocation` doc comment names the board config.

`lym gate test` over `./internal/loomcli`, `./internal/darnengine`, `./internal/parentdirective`, `./internal/shuttleengine/claudeengine` and `./contracts/stencils` passed on the first batch, and `./internal/loomcli` with `./internal/parentdirective` passed after the self-check changes.
`lym loom lint-comments` reports ok.

## Self-check

All three forks returned a report; the reports are saved beside this file as `round-1-fixer-report.lens-<lens>.md`.

- fix-code-consistency: no findings.
- fix-code-correctness, LOW, missing conditional fragment gets the config way forward: fixed, as the plain wrap named under F5.
- fix-code-correctness, LOW, the new Preflight fragment read has no test: fixed, with the subtest named under F5.
- fix-code-correctness, LOW, stale `TestAsk` doc comment: fixed, merged with the fix-proposal finding of the same text.
- fix-code-correctness, LOW, `review_base` renders `none` when no `ReviewBase` is set: disputed, premise false as a defect.
  The full rubric renders the same marker through the same `noteOrNone` fill, so the brief degrades as the full rubric does.
- fix-proposal, LOW, stale `TestAsk` doc comment: fixed, see above.
- fix-proposal, LOW, no test of the `entryLabelsError` branch: fixed, with the table row named under F4.

## Disputed

- Self-check finding "review_base renders none when no ReviewBase is set" (fix-code-correctness, LOW).
  Ground: `premise false`.
  Rebuttal: the brief's marker degrades exactly as the full rubric's does, which the fork named itself (`rubric.go:59` fills it as `noteOrNone` for every rubric), so the brief adds no new failure.
  Evidence: `internal/shedadapters/rubric.go:59`.

## Deferred

Nothing deferred.

## Rulings

No parent ruling reached this round.
