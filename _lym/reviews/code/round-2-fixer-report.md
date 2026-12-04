---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

F1, commit `731bbdd21`:

- `internal/boardengine/park.go`: removed the front-task branch of `Parks.Of` and its doc-comment sentence.
- `internal/boardengine/doc.go` and `internal/dobbyengine/doc.go`: removed the front-task exemption from the `# Park` section and the start rule.
- `internal/boardengine/park_test.go`: the front-task release row of `TestParkGuards` is now a refusal row,
  `TestListTasksBrief_CarriesPark` wants the project's park on `front-fix`, and both doc comments agree.
  The `newParkBoard` doc comment states no exemption, so it is unchanged.
- `_lym/landing/summary.md`: replaced the exemption sentence under `## What changes`.
  `lym loom validate-description` passes.

The premise the review left unverified, how callers of the filer surface a refused release:
the one production caller of `fronttask.File` is `failedEnd` in `internal/adoptcli/fixloop.go`,
which returns `fixFilingError`'s notice line carrying the board's refusal.

F1, commit `da56c24fd`, from the self-check:

- `internal/adoptcli/fixloop.go`: the `fixFilingError` doc comment claimed the try count is unchanged;
  it now says that a filing refused at the release leaves its draft and has counted its try.
- `_lym/landing/summary.md`: added the same consequence for a park.

Red check: with the front-task branch put back into `Parks.Of`,
`TestParkGuards/the_operator_releases_a_parked_project's_front_task` failed with `write passed; want it refused`,
and `TestListTasksBrief_CarriesPark` failed with `park of front-fix = {reason: by:}`.
The break was restored and the tree was clean afterwards.

Tests: `lym gate test` passed on `boardengine`, `dobbyengine`, `fronttask` and `adoptcli` after the first commit,
and on `adoptcli` again with the comment change.

## Self-check

- fix-code-correctness, LOW, stale `fixFilingError` comment and a spent try: fixed differently,
  the comment and the change description now state the behaviour; the counting is unchanged (see Deferred).
- fix-consistency, LOW, stale `fixFilingError` comment: fixed.
- fix-affected-set, LOW, the same comment against the new summary sentence: fixed.
- fix-proposal, MEDIUM, a refused release under a parked project spends an adopt-fix try each time:
  fixed differently, as for fix-code-correctness.

## Disputed

None.

## Deferred

- From the self-check, not a review finding: while a beam's project is parked, each failed adopt check with tries left
  files a fix task, counts a try, and has the release refused; at `beam.adopt_fix_tries` nothing more is filed,
  although no fix run started.
  The order (hold written between creation and release) is the documented contract of `failedEnd` and predates this task.
  Closing it needs the parent to decide whether a filing refused by a park should count a try;
  with the task's scope closed, that is a board note for a new task.

## Rulings

None reached this fixer session. The in-scope ruling on the prior round's F2 reached the review as this round's F1.
