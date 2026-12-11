---
verdict: APPROVED
findings:
  - id: F1
    carries: F3
    severity: LOW
    class: decision
    location: internal/boardengine/board.go:282
    summary: A saved write whose render failed reports the warning only through logger.Warn on stderr and in the trace; no write report, JSON `warning` key or Go caller sees it, a gap the arbiter ruling arbiter-r1-38217f already accepted
    fix: "Two choices for the run's parent: accept the stderr-only warning as meeting the goal's render warning, as the arbiter ruling arbiter-r1-38217f in the decision record's Rulings section already did (follow-up filed as the board note board-raddle-wai-followup-38217f), or build it into the result, so that the write methods' reports (for example WriteReport and PromoteResult) carry a render warning and the board CLI prints it under its existing `warning` key. The ruling says the run keeps the code as it stands, so the fixer changes nothing for this finding."
prior:
  - id: F1
    status: resolved
    answer: "Rerender's fn returns rerenderOnly{}, and the RenderToDisk branch of boardCriticalSectionRollingBack returns the render's error wrapped as `render: <err>` for that result, so `lym board rerender` (internal/boardcli/cli.go:440) prints the error and refreshBoardAfterWrite (internal/configcli/configcli.go:849) warns; TestRenderFailureAfterTheSaveKeepsTheWrite asserts Rerender's error."
  - id: F2
    status: resolved
    answer: The promote help's last example now names the note handle B4, the depends_on field line says a Sketch takes none, and the prose says a promote that leaves a Sketch a depends_on is refused.
  - id: F3
    status: open
    answer: The decision record carries the arbiter ruling arbiter-r1-38217f accepting the gap, but no added entry is listed for this round, so the format lets the held finding take only open; carried as F1 for the parent to close by that ruling.
  - id: F4
    status: resolved
    answer: orch-role.md now says to promote on the operator's word with `lym board promote` and no depends_on, with no hold until a wait lands, as the fix asked; the Put it to the operator line stays.
  - id: F5
    status: resolved
    answer: "sketchRefusedNotice's raddle upsert now carries an empty depends_on, so checkRaddleWaits accepts it and the following set-status release leaves no wait."
  - id: F6
    status: resolved
    answer: repointDependents passes a nil replacement for an open KindTask with RecipeRaddle, so the run entry is dropped and no part is added; the new TestFileRaddle subtest pins both the raddle dependent and an ordinary waiter.
  - id: F7
    status: resolved
    answer: The web promote passes an empty depends_on when the view entry has DecisionFile set and its record is stored or it carries the sketch label; DecisionFile is set exactly when the entry is discussed (internal/boardengine/view.go:244), so the condition matches store.promoteTo's raddle rule at internal/boardengine/store.go:970-972.
---

### [LOW] Post-save render warning reaches only stderr (carried F3)

**Location:** `internal/boardengine/board.go:282`
**Issue:** A write that saved but whose `RenderToDisk` failed returns its result and logs `logger.Warn`; the warning lands in no write report or JSON output.
The decision record's ruling arbiter-r1-38217f accepted this gap and told the run to keep it as it stands.
The prior-findings rules let a held `decision` finding resolve only by quoting a listed added entry, and this round lists none, so the finding is carried for the parent to close by that ruling.
The rubric says a ruling-settled finding is not raised again; the review-file rules win here, since they bind the frontmatter, and the severity is lowered to LOW to match the ruling.

## Focus verdicts

- Rerender and the render branch: a failed render reaches Rerender's caller as `render: <err>` through the rerenderOnly marker.
  `lym board rerender` prints it through outputError, and refreshBoardAfterWrite logs its warning.
  Every other write that saved returns its result and recordErr, logs the warning, and still appends its event and starts the sync.
  The rerenderOnly result falls through every type switch after the mutation unchanged, and boardWriteDraft only type-asserts mergeResult, so the marker breaks nothing on the way.
- Where the warning goes: stderr and the trace through logger.Warn, which the record's ruling accepts; carried as F1 only for the format's reason above.
- The promote and convert texts: the promote help, the board skill, sketchRefusedNotice, the web handler, the autonomy notice and the orch role each give a command checkRaddleWaits accepts.
  A CLI promote of a Sketch whose note holds a depends_on is refused with the way forward `"depends_on":[]`, which the help and the skill both name.
  On timing, the autonomy notice promotes at once and the orch role promotes on the operator's word with no hold on a wait landing.
  The orch role still offers the operator to say what the Sketch waits for; round 1's F4 fix kept that line on purpose, so this round raises nothing on it.
- The raddle filing repoint: an open raddle dependent of the run entry now only loses that entry, so checkRaddleWaits sees no new slug and the filing is not refused.
  Merge strips removed slugs from dependents and adds none (`Store.removeEntry`), and a rename renames the loaded entries' depends_on too (`renameSlug`), so neither adds a wait to a raddle task.

## Checks run

- `go build` of internal/boardengine, internal/boardserve, internal/boardcli and internal/loomcli, and `go vet` of internal/boardengine and internal/boardserve: clean.
