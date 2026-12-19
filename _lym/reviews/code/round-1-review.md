---
verdict: APPROVED
---

The review range is `d07e905352b181de30082260877956e3423ef9fe..HEAD`, one commit, `f6eab64e3`.
It turns the single retry-prompt constant into the list `apiErrorRetryPrompts`, which holds both wordings.
`holdsOnlyAPIErrorPrompt` now matches a box whose joined words equal exactly one entry of that list.
New rows in `TestIdleSession` and `TestInputBoxText` cover the newer wording.

Neither the three lenses (code-correctness, code-affected-set, code-scope) nor the handler's holistic review found a defect.

## Focus entries, each driven

- **Revive path.**
  `IdleSession` (`session.go:109`) and `InputBoxText` (`session.go:135`) both consult the matcher.
  `readBox`/`judgeReadiness` (`readiness.go:116`, `:163-165`) takes its draft text from `InputBoxText`, so the `the input box holds a draft` refusal no longer fires on the newer wording.
  `StrayInput`, `clearUnlandedText` and `boxHoldsSentText` read the box through the same method,
  and `tenderengine.reviveSession` reaches them through `SendConditioned` (`resume.go:573`).
  No other check on that path reads the wording, so both wordings now behave the same.
- **Exact match.**
  `slices.Contains` compares the box's whole joined text against each entry.
  A draft that only opens with either wording, a box holding both wordings, or a wording in another letter case does not match and still reads as a draft.
- **Tests.**
  The new `TestIdleSession` row (`session_test.go:66-70`) and the new `TestInputBoxText` row (`session_test.go:247`) put the newer wording through both consulting functions.
  Without the change, the first would return false where the row wants true, and the second would return the text where the row wants empty.
  Both are rows in existing tables, which the test-economy rule admits.
- **Comments.**
  The docs on `apiErrorRetryPrompts` and `holdsOnlyAPIErrorPrompt` stand alone, say what the code does, and match the record's Cause.
  The `IdleSession` and `InputBoxText` docs speak of the prompt in the singular, which still holds for one prompt with two wordings.
- **Commit and trailer.**
  The message and its `Root-Cause:` trailer name the defect the diff removes: the matcher knew only the older wording.
  This agrees with the decision record's Cause.

## Holistic checks

- The diff builds every goal point: both wordings are recognised, the newer wording is tested through both functions, and the revive path now runs.
  The older wording's rows existed at the base.
- PATTERN-code-conventions: each literal is declared once in one named package var, since Go has no const slice.
  PATTERN-shuttle-provider-seam: the wording stays under `internal/shuttleengine/claudeengine`.
- The change description's claims match the diff.
  Its `two-way` door is sound, since the diff changes no record format, config meaning or outward push, and the blast radius `shuttle` covers what a matcher in a shuttle engine can break.

## Rejected

- There is no row for a draft that only opens with the newer wording.
  The exact-match branch it would pin is shared with the older wording and already held by `a draft that only opens with the API error prompt`, so by the test-economy rule this is no finding.
