---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    location: internal/haltnote/haltnote.go:21
    summary: The routedPrefix comment says the route opens a history row's fourth field, but a folded routed row now carries the fold field fourth and the route fifth.
    fix: "In internal/haltnote/haltnote.go, replace the comment line `// routedPrefix opens a history row's fourth field.` with a position-free line such as `// routedPrefix opens a history row's last field when the row's step routed the run on.` Keep the second comment line as it is."
    origin: lens:code-affected-set
  - id: F2
    severity: LOW
    class: consistency
    location: internal/haltnote/haltnote_test.go:70
    summary: The new TestRenderParse row folds a reroute row, which appendOrFold never produces, since foldsInto folds only budget-exempt Stucks.
    fix: "In internal/haltnote/haltnote_test.go, in the row named `a folded row names its repeat count and newest time before its route`, change `Outcome: \"reroute\"` to `Outcome: \"stuck\"` and change `/ reroute /` to `/ stuck /` in its wantContain string. A folded Stuck that carries a route is a row the shed writes: the default arm of run.go's Stuck switch (internal/shedengine/run.go:448-452) writes a budget-exempt Stuck with RoutedTo set to the row's OnStuck, and foldsInto (run.go:809-823) folds two such entries that have the same RoutedTo."
    origin: handler
---

The diff makes the change the Goal asks for.
`writeHaltNote` now copies `Repeats` and `LastAt` into each row, and `Render` writes `repeats <N>, last at <time>` on a folded row.
`Parse` reads that field back in either order beside the route.
Both added test cases fail on the base and assert the rendered bytes, and the haltnote case also checks the round trip through `reflect.DeepEqual`.
The commit's `Root-Cause:` trailer names the defect the diff removes.
`internal/haltnote` still imports only the standard library, so `PATTERN-sole-parsers` holds.

### [LOW] routedPrefix comment names a field position that no longer holds

**Location:** `internal/haltnote/haltnote.go:21`
**Issue:** The comment says `routedPrefix` opens a history row's fourth field.
`Render` (`haltnote.go:85-90`) now writes the fold field before the route, so on a folded routed row the route is the fifth field, as the new fixture at `haltnote_test.go:74-75` shows.
The other comments on the const block, `Row` and `Render` still hold.

### [LOW] Test fixture folds a row outcome the shed never folds

**Location:** `internal/haltnote/haltnote_test.go:70`
**Issue:** The fixture gives a folded row the outcome `reroute`.
`foldsInto` (`internal/shedengine/run.go:810`) returns false unless both entries are budget-exempt Stucks, and the reroute entry `rerouteStuck` writes (`internal/shedengine/reroute.go:59`) is never budget-exempt.
The fixture therefore describes a note no halt can write, which the focus directive asked to settle.
The `loomcli` case (`internal/loomcli/halt_test.go:183-192`) folds a Stuck, which the shed can produce.

## Rejected

- Code-correctness NIT: `parseRow` cuts a route value that holds ` / `. A route is a recipe row name, no row name holds the separator, and the base already broke on a producer that held it. This is a scenario the code's own inputs rule out.
- Crash-resume note's `writeHistoryRows` (`internal/loomcli/halt.go:43-54`) omits the fold too: no finding. The Goal names the halt note only, that writer also omits the route, and the change description records leaving it alone.
- `parseRow` on older notes, an unknown field and a malformed repeats field: no finding. An older binary's row parses as before. An unknown field is skipped, and a malformed count reads as 0, both within `Parse`'s documented tolerance. No production reader reads `Note.History` (`internal/reportengine/stops.go` reads only the header fields).
- Merge danger: `one-way` with blast radius `friction` covers what the diff can break, since only friction notes change shape and the description names the older-parser effect.
