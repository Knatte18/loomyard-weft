```yaml
lens: code-scope
outcome: reported
```

Task: trace every change in the diff to a goal point of the decision record, and every goal point to a change (lens code-scope).

**Decisions** (the record holds no `Added after Discussion` entries)

- G1: each round carries its own points beside its scope in `divide.go`, and the worker stencil prints them.
- G2: short and long get the given text, and doc gets none.
- G3: each round carries its own default rate: short about 2.3, long and doc 1.25.
- G4: `lym rewrite divide --help` prints each round's default rate beside its model and target.
- G5: the text itself, a lead sentence and six points, with point 4 holding within the round's scope and the worker's own files.

**Per change**

| Change | Traces to |
|---|---|
| `Round.points` field, `"points"` value and `FillOptional` in `Divide` (`divide.go`) | G1; the optional marker is forced by G2's empty doc round |
| `{{if .points}}` block in `rewrite-template-worker.md` | G1 |
| `codePoints` set on short and long, unset on doc | G2 |
| `codePoints` text | G5 |
| `Round.Rate` with 2.3, 1.25 and 1.25 | G3 |
| `DefaultRate` removed; `MeasuredRate` and `measuredRate` take a `Round` | forced by G3 |
| Rate column in the help's defaults, and `%6d` alignment | G4; the alignment is part of the same table |
| Help prose, `--rate` flag text, `divide` doc comment | forced by G3, since the old text named one common default |
| `doc.go` line on the round's default rate | forced by G3 |
| `rate_test.go` call with a `Round` | forced by the signature change |
| Integration test target 31000 to 45000, with its comment | forced by G3: at 2.3, 31000 would put `src/b.go` and `src/c.go` over the target differently from the case the test holds |

**Per decision**

- G1: field, fill and stencil block. Built.
- G2: `codePoints` on the two code rounds only. Built.
- G3: `Round.Rate` and the `MeasuredRate` fallback. Built.
- G4: the help's rate column. Built; the help output in context shows 2.30, 1.25 and 1.25.
- G5: `codePoints`. Built. The lead sentence and points 1, 2, 3, 5 and 6 match the record word for word apart from line breaks. Point 4 adds "among the text you are to rewrite in your own files", which carries the record's closing sentence on point 4.

No change is without a decision, and no decision is without a change. The diff has no `Pattern-Departure:` trailer and needs none for scope.

**Findings:** none.

**Tool calls:** none. No throwaway repository was created.
