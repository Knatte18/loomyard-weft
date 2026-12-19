---
verdict: BLOCKING
findings:
  - id: F13
    severity: BLOCKING
    class: scope
    location: _lym/plan/15-planparser-findings-table.md:80
    summary: "Card 15's row rule keeps deleted cases by check finding count only, so the assertions that Reparse keeps the part scope and that each refusal names its way forward are deleted with no destination."
    fix: "In card 15's Intent, after the row rule, add two sentences. First: the subtest 'a reparsed plan keeps the scope' of TestValidate_PartScope (validate_test.go:2816-2834) stays as a subtest of TestValidate_Findings and asserts that Reparse().Part is the receiver's scope. Second: every firing row whose deleted case asserted text in the finding's Detail asserts the same substring from a literal, and a deleted case that differs from another only in that text gets its own row. Name these in the card: verify-package-missing ('correct the Verify line', 'pass ./internal/x'), verify-module-wide (the --card gate call run in the foreground, and no background), rename-namespace-pair ('Edit cards', 'root file', 'move the pair to a card after it'), path-missing (the 'spell it as' remedy present and absent), directory-target (the file self glyph remedy), part-spot-target (Ref and '**Intent:**'), plan-language-mismatch ('language:', 'language: none'), glyph-malformed ('`language: csharp`'), uses-later-target (the reorder sentence). Unverified: that each kept assertion still fails once its code is broken."
prior:
  - id: F1
    status: resolved
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
---

### [BLOCKING] The findings table drops assertions that are not finding counts

**Location:** `_lym/plan/15-planparser-findings-table.md:80`

**Issue:** The row rule keeps a firing row per check ID, a row per further branch and a row per silent accepted input,
and each row asserts "the exact count of that check's findings and the card each names".
Card 15 deletes every finding test of `validate_test.go`, which also assert two other things.

- `TestValidate_PartScope` holds "a reparsed plan keeps the scope" (`validate_test.go:2816-2834`), which pins no check ID.
  It is the one test found that asserts `reparsed.Part = p.Part` (`internal/planparser/overlay.go:97`):
  the twin in `ahead_test.go` asserts `Ahead` only.
- Several cases assert the way forward Go words into `Detail`, such as `validate_test.go:2023`, `:2145` and `:2386`.
  D5 says "A refusal's way forward that Go names stays asserted where its rule is tested."
  A search of the `_test.go` files under `internal/` and `cmd/` for the main such strings found them in no other test of these checks.
  Card 16 states the way-forward assertion for its own table; card 15 does not.

The fix lands on the row rule, which the round 1 fix rewrote;
the sentence on what each row asserts is an unchanged line above it.

## Focus verdicts

- **Line budgets.** The budgets stand in `00-overview.md`, per group of cards, and not in the cards.
  Two look unreachable, and neither is raised: D1 asks only for fewer lines, each package's deletion card takes the rest,
  so neither is blocking, and both lines are unchanged this round.
  - Card 12's "at least 600 lines": the files it works in hold 1025 lines
    (`glyphchain_integration_test.go`, `delta_integration_test.go`, `encloseat_integration_test.go`).
    The typed caller coverage leg alone, with the steps the F1 fix restored, is about 350 of them,
    and the other legs and the hostile-git test stay too.
  - "Cards 6–8, about 400 lines": the removals are the 68-line `stencilpins_integration_test.go`,
    about 35 lines of the resume test and about 40 lines of the parent-push flow, less the two new bad-reed steps.
    The F4 fix narrowed card 8 and widened this gap.
  - Card 15's "at least 1500 lines" of the 2835 in `validate_test.go` leaves about 1100 for the table: plausible, not measured.
- **Exports other packages call.** Not a defect.
  The report-driven deletion cards edit test files and leave production code untouched,
  and no other package can call a `_test.go` declaration.
- **loomrecipe, loomengine and planparser helpers.** A search for helpers used outside their own file found no unplaced one
  among the files the cards delete, the F9 and F10 ones included.
  The dropped assertions of card 15 are F13.
- **Other fold cards.** Cards 2 to 5 pick members at code time by a stated rule, as the overview's targets decision allows.
  `fix_test.go`'s and `review_test.go`'s helpers that other files use all move in card 27.
- **tier1 time.** Not a defect for card 12.
  The cost baseline holds counts and CPU time, not wall time (`pattern/PATTERN-test-speed.md`, "A package holds to its cost baseline"),
  so running legs serially does not raise it.
  The net `tier1` git calls of cards 6 to 8 were not measured; D4's criterion reads them from D6's figures.

## Focus departures

- "Read whole every loomrecipe, loomengine and planparser test file that a card deletes, empties or narrows":
  read whole were `validate_test.go` and `blockrecipes_test.go`.
  The others were checked for cross-file helpers only, since this incremental round raises new findings
  only on changed hunks.
- "Every other card that folds tests into a table or a flow": cards 29 and 30 were not compared subtest by subtest
  with the files they delete, and the `loomcli` and `planglyph` subtests of unchanged cards were not enumerated,
  for the same reason.
- "Is its line budget stated in the card and reachable": reachability was judged for cards 6 to 8, 12 and 15 only.
