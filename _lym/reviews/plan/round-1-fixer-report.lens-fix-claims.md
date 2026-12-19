```yaml
lens: fix-claims
outcome: reported
```

Task: fix-claims check of the sentences this round's fix added or rewrote.

1. **MEDIUM — card 15, the new silent-row sentence: "an accepted input the golden plan does not hold, such as … the file self-glyph pair …".**
   - The golden plan already holds a file rename pair: `internal/planparser/testdata/goodplan/05-rowmapper-rename.md:5` has `` `//internal/boardengine/rows.go` -> `//internal/boardengine/rowsjson.go` ``.
   - So the zero-findings flow already reaches that shape, and the example contradicts the rule it illustrates. A coder would add a row that the rule itself excludes.
   - The `language: none` example holds, since the golden overview is `language: go`.

2. **MEDIUM — card 31, the new sentence: "those rows derive the copy's path from `ParentCopyPath`, as the settle test does".**
   - The same card's Intent says each row asserts the records it leaves and its refusal "from literals".
   - The new sentence tells the settle rows to take an expected value from the code under test, so the two cannot both be followed.
   - The claim about today's settle test is true (`internal/burlerengine/parentreview_test.go:645-646`).

The other added or rewritten claims I checked hold. That includes "Its `go list` loads stay parallel" in card 12: type-load subjects come only from Delete groups and `Resigns` (`internal/planglyph/callercoverage.go:255-270`), and the serial git legs that pass the plan gate hold neither.

Tool calls:
- Grep of `assertPlanGate`, `planGatePass`, the loader call sites and the goodplan rename lines: my context lacked the gate's load path and the golden plan's content.
- Grep of `coverageSubjects`: my context lacked which cards trigger a type load.
- Grep of the rest of its card loop: the previous output stopped before the `Resigns` branch.
