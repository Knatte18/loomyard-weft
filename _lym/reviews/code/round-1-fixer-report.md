---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
---

## What changed

- F1, F2, F3, F5 (commit `89468ff9f`):
  - F1: step 4 of `burler-fix-self-check` points at the dispositions and restates none of them.
  - F2: the dispositions block of `twill-judge-critical` stands above step 4, which now says `by the rules above`.
  - F3: the wait sentence moved to `twill-directive`, `burler-fix-self-check` and `burler-cluster-fan`.
    `fan-fragment-run` takes a `{{.fan_member}}` marker, and `burler-assist-cluster-fan` includes it.
    The renderers in `twilldirective` and `burlerengine` each take the added key, which closes the finding's unverified fact.
    The fragment's phrase row now matches `that returned no report gets its file too`, so it catches a copy worded with either member word.
  - F5: `weaver-template-batch` includes `loom-fragment-worktree-root`.
    `RenderBatchPrompt` fills `worktree_root` from `RepoRoot`, which `run.go` sets to the worktree root.
  - `internal/burlerengine/template_test.go` gained the include entries for `fan-fragment-dispositions` and `loom-fragment-external-tools`.
    Its tests failed in the first gate run without them.
    The review raised no finding for this, and by inspection the failure predates this round.
- F7 (commit `7f21713e1`): the gate fixers' commit rules name the trailer's shape.
- F8 (commit `c309d0a89`): the fill error of `makeChangeList` names all three stencils.
- F9: the change description's blast radius is `prompts`.
  Its include table, its fan-fragment design decision and its `twill-judge-critical` check now describe F2, F3 and F5 as built.
  `lym loom validate-description` passed.
- F10 (commit `c715a38ca`): the trailer-shape line follows the `implementer-fragment-card` include.

Red checks, both in `./contracts/stencils`, tier 0:

- `TestStencils_TopLevelMarkers/fan-fragment-run` failed with the fragment's `{{.fan_member}}` replaced by `fork`:
  it reported two markers where three are wanted.
- `TestJobTexts_JobPhraseOnlyInItsOwner` failed with a `subagent` copy of the save sentence added to `burler-assist-cluster-fan`.

## Self-check

No fork finding.
All three lenses (`fix-code-correctness`, `fix-code-consistency`, `fix-proposal`) returned a report.

## Disputed

## Deferred

## Handed to the parent

## Rulings
