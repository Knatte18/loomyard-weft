```yaml
lens: code-affected-set
outcome: reported
```

I reviewed under the code-affected-set lens: what the diff's changes force outside the lines it touches.

**Per change, the affected set and whether it is covered:**

1. **`haltnote.Row` gains `Repeats` and `LastAt`** (`internal/haltnote/haltnote.go:58-61`).
   - The one production constructor is `writeHaltNote` at `internal/loomcli/halt.go:80`. It is updated: covered.
   - The test constructors in `internal/reportengine/*_test.go` (`haltNoteFiles`, rounds, weeks, wakes, timing) build Notes with no History, so they are unaffected: covered.
   - The production reader `internal/reportengine/stops.go:137-161` (`readHaltNotes`, `noteStop`) reads only Producer, State, Anomaly and Reason, never `History`: unaffected.

2. **The row Render writes gains a `repeats <N>, last at <time>` field before the route** (`haltnote.go:85-87`).
   - The new-format reader is `parseRow` (`haltnote.go:163-173`). It is updated: covered.
   - Tests that assert the row bytes are `internal/haltnote/haltnote_test.go:59,74` and `internal/loomcli/halt_test.go:149,191`. The new rows are asserted, and the unfolded goldens (`blockedGolden`, `historyRows`) still hold: covered.
   - Of the stencils, `contracts/stencils/friction/friction-template-reflection.md:28,47-60` names halt notes but no row layout, so it is unaffected. No spec or doc under `contracts/`, `docs/` or `pattern/` states the row layout (searched).
   - An older binary's `Parse` reads the new rows into its `RoutedTo`. The change description's Merge danger section names this: covered.
   - The comments in the const block are not covered. See finding 1.

3. **`parseRow` now reads every trailing field by prefix.**
   - Its callers are `Parse` only (`haltnote.go:123`), and `Parse`'s doc ("skipping every line it does not know") still holds.
   - The package doc at `internal/haltnote/doc.go` says "reads them back tolerantly", which still holds: covered.

4. **`writeHaltNote` now copies `Repeats` and `LastAt`** (`halt.go:80`).
   - Its callers are `reflectHalt`, `loomAfterStep` and `failedHalt`. They pass the status history through unchanged, so they get the new fields with no edit: covered.
   - `writeHistoryRows` and `writeCrashResumeNote` (`halt.go:43-54`, `entryobservation.go:182`) write their own row format and are not touched by this change. Whether they belong in scope is the scope lens's question.

5. **Rules, PATTERN entries, commit message.**
   - `PATTERN-sole-parsers`: `internal/haltnote` stays the sole renderer and parser, and it still imports only the standard library (`strconv` and `strings`): covered.
   - Declared PATTERN changes: the directive declares none, so there is nothing to check.
   - Commit f9051d910 carries no `Pattern-Departure:` or `Loosened-Check:` trailer, and needs neither.
   - Its `Root-Cause:` trailer names the defect the diff removes: `writeHaltNote` copied no `Repeats` or `LastAt`, and `Row` had no field for them. That matches `halt.go:80` and `haltnote.go:58-61`: covered.
   - Stencil wording: the diff changes no stencil.

**Findings**

1. **LOW, consistency.** `internal/haltnote/haltnote.go:21` — the comment on `routedPrefix` says it opens "a history row's fourth field". A folded and routed row now puts the fold field fourth and the route fifth, as `Render` at `haltnote.go:85-90` writes and the test fixture at `haltnote_test.go:74-75` shows. The comment is now wrong.
   - Fix: describe the route field without a position, for example as the trailing field that names the producer the run was routed on to.

Tool calls:
- One grep over `internal`, `cmd`, `contracts`, `docs`, `pattern` and `PATTERN.md` for `routed to `, `repeats N` and `fourth field`. I needed to check that no other test, fixture or doc asserts the halt-note row layout, and the manifest's earlier greps were keyed on symbol names, not on the rendered row text.

I created no throwaway repositories.
