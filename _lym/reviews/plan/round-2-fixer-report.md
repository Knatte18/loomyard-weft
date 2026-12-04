---
dispositions:
  - id: F3
    disposition: fixed-differently
    reason: "The proposed wording was applied, then widened after the self-check: it still listed the gaps one by one and missed some, such as a level beside a call result, a slices lookup over a list of literals, and strings.EqualFold. The bound now says the scan catches only the three match forms and that review holds every other comparison of a level, then names those cases as examples. No match rule or target changed."
---

# Round 2 fixer-report

## Changes

- F3, `_lym/plan/09-autonomy-table-pattern.md` Intent: the bound the background file states now says the scan catches only the three match forms and that review holds every other comparison of a level.
  It names these cases as examples:
  - two level-typed variables;
  - a constant the first form does not list, whatever the other operand is called;
  - a level string literal beside an operand not named for a level;
  - a level beside a call result;
  - `slices.Contains` or `slices.Index` over a list holding none of the listed level constants;
  - a call such as `strings.EqualFold`.

  The premise holds: the first match form needs one of the listed constants, and the second needs an operand named for a level, so `level == localFull` and `root.Value == "full"` pass the scan.
  The review's wording was applied first, then widened after the self-check's findings, as the disposition explains.
  No match rule or target changed.
  The fix changed plan prose only, so no test needed a red-check.

## Self-check

- fix-consistency: no findings.
- fix-claims: no findings. It noted the literal-list and `EqualFold` gaps as present before the fix; the widened bound now names them.
- fix-proposal, MEDIUM: the proposed bound replaced one incomplete list with another, missing a level beside a non-literal expression or call, a `slices` lookup over literals, and `strings.EqualFold`. Fixed: the bound now says the scan catches only the three forms and names those cases.
- fix-affected-set, LOW: the bound omitted a `slices.Contains` or `slices.Index` over a literal list holding none of the level constants. Fixed by the same change, merged with the fix-proposal finding.

## Disputed

None.

## Deferred

None.

## Rulings

None.
