```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: find what the diff's changes force outside the lines it touches, and every member of that set the diff leaves wrong.

**What each change affects, and whether the diff covers it**

1. **`gatecore.InertCarryFacts.ExactTreeOnly` removed; `CarriesOverInert` no longer refuses a Finalize call**
   - Caller `gatecli/green.go` `carriesOverInert`: covered.
   - Row in `gatecore/green_test.go` `TestCarriesOverInert`: removed, and the integration test now covers the behaviour.
   - No other references to the field exist outside `_lym` or `.lym`.
2. **Finalize's gate key now takes an inert carry, so its contract changes**
   - `gatecli/doc.go` inert-paths paragraph (lines 320–330): covered.
   - `gatecli/doc.go` Green record paragraph (line 578): covered.
   - `greenRun.exactTreeOnly` field comment, `openGreen` doc, `subtract` doc and `carriesOverInert` doc: covered.
   - `docs/dotnet-hub.md` Parent-Align/Finalize paragraph (lines 168–170): covered.
   - `docs/dotnet-hub.md` "Inert paths" section (lines 140–141): **not covered**.
   - `gatecore/green.go` `GreenOpening.ExactTreeOnly` field doc (line 47) and `OpenGreen` doc (line 53): **not covered**.
   - `gatecli/doc.go` line 566 ("The hub's record holds only passes that ran on their tree, never an inert carry"): still true.
   - `gatecli/doc.go` line 318 (the Finalize gate of an inert-only change runs no tier): still true.
   - `greenEntry.RanOnTree` comment (`green.go:85-87`): still true.
   - `pattern/PATTERN-gate-slot.md` "Gate carry" section: it states no Finalize exclusion, so it still holds.
   - `PATTERN.md` `PATTERN-gate-slot`: unaffected.
3. **`newestWholeAncestor` signature gains `ranOnTreeOnly`**
   - The three callers: `green.go:602`, `scope.go:848` and `green_test.go:439`. All three are covered.
4. **Rubric checks**
   - This round declares no PATTERN changes, so there is nothing to land.
   - Commit messages: the `Root-Cause:` trailer is present and names the refusal the diff removes. No `Pattern-Departure:` trailer is present and none is needed.
   - No stencil is changed.

**Findings**

- **MEDIUM**, class `consistency`, `docs/dotnet-hub.md:140-141`.
  The "Inert paths" section still reads "Finalize's gate takes no such carry: it reuses a pass only of the exact tree it lands, or of a tree that the format step alone turned into it."
  That contradicts the new behaviour, and it contradicts the diff's own edit at lines 168–170 of the same file, which says Finalize carries over a moved parent that changed inert files alone.
  Evidence: `docs/dotnet-hub.md:140-141` against `:168-170`, and `internal/gatecli/green.go:602`.
- **MEDIUM**, class `consistency`, `internal/gatecore/green.go:47` and `:53`.
  The `GreenOpening.ExactTreeOnly` field doc says the call "stands only on passes of its own tree, formatting differences aside".
  The `OpenGreen` doc says "The key that lands a change carries only a pass of its exact tree, formatting differences aside."
  Both are now wrong: a Finalize call also carries an ancestor's ran-on-tree pass over inert-only history. The diff updated the matching `greenRun.exactTreeOnly` and `openGreen` comments in `gatecli` (`green.go:399-403` and `:424-425`) but left these two unchanged.
  Evidence: `internal/gatecore/green.go:47` and `:53`, against `internal/gatecli/green.go:399-403`.

I created no throwaway repositories.

Tool calls:
1. A grep across `.go`, `.md`, `.yaml` and `.tmpl` files for statements about Finalize and the inert carry, `ran_on_tree` and the exact tree. My context held only the diff's own files.
2. A read of `docs/dotnet-hub.md:125-160`, the inert-carry mentions in `PATTERN.md`, `pattern/PATTERN-gate-slot.md` and `gatecli/doc.go`, and a search of landingshed and stencils. The diff shows only one hunk of `dotnet-hub.md`, and the doc and pattern wording outside that hunk was not in my context.
3. A read of `gatecli/doc.go:555-580` (the Green record paragraph), `gatecore/green.go:36-66` (the `GreenOpening` and `OpenGreen` docs), and a repository-wide search for leftover references to `ExactTreeOnly` and the removed test row. My context held only the diff hunks of these files.
