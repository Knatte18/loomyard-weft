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
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

# Round 1 fixer-report

## Changes

- **F1** (commit 10243b5c9): `internal/shuttleengine/subagentbrief.go` is deleted.
  `heddleengine.ShellDirectoryRule` (`internal/heddleengine/shipped.go`) returns the text after the heading of the shipped entry `lym-shell-directory`.
  It panics when the entry or its heading is missing.
  Both engines build the brief sentence from it: Claude through `subagentShellDirectoryBrief`, Codex inside `subagentPassage`.
- **F2** (commit 10243b5c9):
  - The Codex `subagentPassage` returns the brief, plus the skills sentence when skills are given, for an empty effort.
  - The Claude `subagentPassage` always emits the brief, independently of `subagentEffortText` and of the TTL.
  - Doc comments are updated in both `subagents.go` files, in `claudeengine/doc.go` and in the Codex Prepare doc.
  - The Codex rows `EffortCodexDoesNotList` and `NoEffortForTheRole` now expect the passage item.
  - The Claude test gains the row `NoAgentsEffort_BriefStill`, which launches with a zero agents config.
    The open question in the fix, whether a no-effort row was possible, is settled: a zero `shuttleengine.Config` gives no effort.
  - Every test that pins the full appended prompt or developer instructions of a no-effort launch now expects the brief:
    - Claude: `prepare_test.go` (two sites) and `settings_test.go`.
    - Codex: the helper `wantCreelHead` became `wantInstructionsHead`, which takes the question-deny flag and the skills, in `prepare_test.go` and `usersetup_test.go`.
  - The open launch (`writeOpenFiles`) writes no subagent passage, so its expectation in `command_test.go` is unchanged.
- **F3** (commit 10243b5c9): the sentence now reads "Write this rule into the brief of each fresh subagent you spawn: " followed by the shipped rule.
  The `noCDBrief` const in the Claude test and the Codex probe match the new wording.
  The Codex skills sentence opens "The brief also names", so it no longer starts with "Its".
- **F4** (`_lym/landing/summary.md`, not committed): the per-engine check was not made.
  The summary says so, drops the claim "A fresh subagent does not reliably get it", and calls the sentence reinforcement.
  `lym loom validate-description` passes.
- **F5** (commit 7051916f5): `docs/overview.md` says the appended prompt has each fresh subagent's brief forbid `cd`.
- **F6** (commit 5a6626508): both `darn-subagents.md` stencils and Claude's `assist-fan.md` list the no-`cd` brief among what a prompt takes from the passage.

Red-check:
- Break: the brief was removed from both engines' passages (Claude `sentences := []string{}`, Codex `ShellDirectoryRule()[:0]`).
- Run: `lym gate test --tier 0` on `TestPrepare_TellsTheSessionWhatItsSubagentsGet` and `TestPrepare_SubagentTerms`.
- Result: all 9 rows failed (4 Claude, 5 Codex), including `NoAgentsEffort_BriefStill`, `NoEffortForTheRole` and `EffortCodexDoesNotList`.
- Restore: both edits were restored, and `git diff` was empty afterwards.

Gate: `lym gate test` on `claudeengine`, `codexengine` and `heddleengine` passes, with 0 failures.
A later run on `codexengine`, `heddleengine` and `stencilstore` after the self-check fixes also passes.
`lym loom lint-comments` passes.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal, LOW: `ShellDirectoryRule` reads the shipped layer and ignores a lym override.
  Fixed as proposed (commit 96a05414b): the doc comment and the summary say it is the shipped text even where an override is in force.
- fix-proposal, LOW: with no effort, the Codex skills sentence says "the child" and "A child", but no sentence introduces the child.
  Fixed as proposed (commit 96a05414b): the sentence says "subagent".
- fix-code-consistency, LOW: the Claude and Codex `subagent-lookups.md` stencils left the no-`cd` brief out.
  Fixed as proposed (commit 233eaef5d).
- fix-code-consistency, LOW: the Codex paragraph of `docs/overview.md` left the no-`cd` brief out.
  Fixed as proposed (commit 233eaef5d).

## Disputed

None.

## Deferred

None.

## Rulings

None.
