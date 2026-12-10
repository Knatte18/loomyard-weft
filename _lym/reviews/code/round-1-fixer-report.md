---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The proposed wording \"ORCH.md keeps its own intro\" contradicts the summary's design bullet, which says that intro changed in this diff. The sentence instead says ORCH.md's intro points to SESSION-PROMPTS.md, and the table row's \"Unchanged\" was corrected to match."
  - id: F3
    disposition: fixed
---

# Round 1 fixer-report

## Changes

- **F1** (commit `40b7b28c6`): in `TestRenderBoltFiles`, the index-order check now walks a literal list of the view files instead of `targetViews`:
  `AgentFilesFileName`, `SessionPromptsFileName`, `OrchPromptFileName`, `BoardPolicyFileName`, `ClaudeSettingsFileName`.
  Red-checked: with the `BoardPolicyFileName` and `ClaudeSettingsFileName` rows of `targetViews` swapped, the tier0 run of `TestRenderBoltFiles` failed at `overview_test.go:151`
  (`HEDDLE.md holds "\n## \`CLAUDE-SETTINGS.md\`\n" at 2782; want it after the file before it, at 3734`).
  After the swap was restored, `git diff` was empty, and the test passes on the committed tree.
- **F2** (not committed, since `_lym` is not committed by this round): in `_lym/landing/summary.md` under `## The files`, the sentence now reads
  "Each file but `ORCH.md` opens with what it shows and a pointer back to `HEDDLE.md`; `ORCH.md`'s intro points to `SESSION-PROMPTS.md` instead."
  This differs from the proposed "keeps its own intro" wording because of the self-check finding below.
  The table row for `ORCH.md` no longer says "Unchanged" and now notes that only its intro changes.
  `lym loom validate-description` passes.
- **F3** (commit `79195c367`): `pattern/PATTERN-heddle-instructions.md:18` now says "the files `heddleengine.BoltFiles` lists leave it out".

`lym loom lint-comments` passed before the commits.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal, LOW: F2's proposed "`ORCH.md` keeps its own intro" contradicted the summary's design bullet, which says that intro changed in this diff, and its "Unchanged" table row reinforced the wrong reading. Fixed as proposed by the lens, and the table row was also corrected.

## Disputed

None.

## Deferred

None.

## Rulings

None.
