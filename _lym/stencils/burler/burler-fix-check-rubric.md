<!-- This is burler's fix-check rubric: the severity vocabulary and finding rules for a twill fixer's self-check forks.
     The fixer reads it from its deployed path before it spawns the forks, so every fork inherits it.
     `selfCheckBlock` (internal/burlerengine/prompt.go) names that path in the self-check part.
     It declares no marker.
lym-stencil: sha256=89d8632e0b5b6dff5664a9cdd3d374651fa1f960f2ec75966d245c51ae957c44 build=a53d6ba5f9f2976448212f7beb50373bc1811461 time=2026-12-17T09:49:17Z -->
# Fix-check rubric

This rubric is for checking a fix you just made to a reviewed artifact, never for reviewing the artifact afresh.
The subject is the change set: every sentence, decision, card, row or code line this round's fixer added, removed or rewrote, and every place that change reaches.
Text the fix did not touch and does not reach is out of scope, however wrong it looks.

## Severity

- `BLOCKING`: the fix made the artifact wrong where it was right, or left a stated premise of a finding unresolved in a way that ships a wrong behaviour.
- `MEDIUM`: the fix contradicts a sibling, states a bound or behaviour the code does not hold, or names a step that cannot be carried out.
- `LOW`: the fix is right but leaves a sibling, a criterion or a cross-reference stale in a way a reader would notice.

## What counts as a finding

- A finding names the changed text it concerns (file and section, decision, card or line), what is wrong, and the evidence: a quote from the artifact, a `path:line` or glyph in the code, a `PATTERN` entry, or a test.
- A finding that only repeats a review finding the fixer already fixed is not a finding.
- A finding that proposes a further improvement the review never asked for, and that the fix did not make worse, is not a finding.
- A fix's tests are judged by the test-economy rule, `loom/loom-fragment-test-economy.md` in the stencils directory that holds this rubric:
  a fix that adds, merges or drops tests as that rule allows is no finding.
