```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, I traced what calls it, reads it or describes it.

**Per change, the set found**

1. **`planparser.AheadScope.Declarations` field, the `AheadCreates` fill and `AheadScope.Declaration`**
   - Producer `loomshed/aheadscope.go:aheadScope` (wired by `gates.go:272` and `partcheck.go:110`): unchanged, and it gets the new field without any edit. Covered.
   - `planparser/doc.go:91-95`: updated in the diff. Covered.
   - Field doc `planparser/plan.go:110` (`Plan.Ahead`): still accurate. Covered.
   - `ahead_test.go:TestAheadCreates`: extended. Covered.
   - Hand-built `AheadScope{...}` literals in tests (`ahead_test.go:84`, `planglyph_test.go:547`, `handle_test.go:481`): they leave `Declarations` nil, and `Declaration` handles that through the nil-map read. Covered.
   - Spec `loom-plan-checks-spec.md:86-106` (path-missing and glyph-not-found under the ahead record): still accurate. Covered.
2. **`renameDeclSource` split into `renameOldSymbol`**
   - Caller `CanonicalizeHandles` (`handle.go:284`): unchanged signature. Covered.
   - `status_enforcement_test.go` allowlist: re-keyed, and the `renameDeclSource` reason now matches the `Glyph.Unit` name-shape entries beside it (`donecheck.go:signatureMismatchFinding`). Covered.
   - `handle_test.go:425` comment mentions `renameDeclSource`: still true through the call chain. Covered.
   - `planparser/handle.go:178-180` `fileUnitRuleApplies` doc: it says `renameDeclSource` takes the Unit "from the RESOLVED old side". On the new ahead path the Unit comes from the Old ref as written, parsed by `ParseRef`, not from a resolved answer. Partly stale (F2).
   - Research reports under `docs/research/` cite `renameDeclSource`: these are measurement records, exempt.
3. **New `rename-old-unresolved` detail for an ahead-created Old side with no declaration head**
   - `planglyph/doc.go:60-62`: updated. Covered.
   - Spec `loom-plan-checks-spec.md:135-141`: updated. Covered.
   - `glyphchain_test.go:383-384` asserts only the check key, card and severity. The detail is unaffected. Covered.
4. **Stencil `loom-fragment-plan-ahead.md:18-19`**
   - It adds a permission and the gap. No existing rule in the fragment is dropped or contradicted. Stencil wording is clean.
5. **Commit messages**
   - `6e5cf39` carries a `Root-Cause:` trailer naming the defect the diff removes: the declaration was derived from quarry alone, and the scope carried no heads.
   - There is no `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed.
6. **Declared PATTERN changes**: the directive declares none. Nothing to land.

**Findings**

- **F1 — BLOCKING — design** — `internal/planglyph/handle_test.go:481`
  - The subtest "created with no declaration head" hand-writes `&planparser.AheadScope{Refs: []string{"sub#Helper"}}`. That is a stand-in for the output of another module (`planparser.AheadCreates`), which `PATTERN-test-stand-ins` forbids: "A test never hand-writes another module's state, records, config or output … drives the real module."
  - The parent test above it already drives the real `AheadCreates` on a parsed dependency plan.
  - Fix: build the scope from a dependency fixture whose card has a plain glyph `Create` target `sub#Helper`, via `planparser.AheadCreates`.
  - Evidence: `pattern/PATTERN-test-stand-ins.md` ("A repository module has no stand-in"); `handle_test.go:476-482`.
- **F2 — NIT — consistency** — `internal/planparser/handle.go:178-180`
  - The `fileUnitRuleApplies` doc says `renameDeclSource` takes the derived Unit "from the RESOLVED old side". Under the new ahead path it comes from the Old glyph as written (`handle.go:151-153`).
  - The comment's conclusion (the handle's unit half is never read) still holds. Only the "RESOLVED" wording is now partly untrue.
  - Evidence: `planparser/handle.go:179`; `planglyph/handle.go:151-153`.

No throwaway repositories were created.

Tool calls:
1. A grep for `renameDeclSource`/`renameOldSymbol` and for files naming `AheadCreates`/`AheadScope`/`rename-old-unresolved`, plus the spec/stencil wording. My context lacked the readers of these outside the diff.
2. Reads of `planparser/handle.go:172-184`, the ahead mentions in `plan.go`/`loom-plan-spec.md`/`gates.go`/`partcheck.go`, `loom-plan-checks-spec.md:86-106`, and the `rename-old-unresolved` asserts in tests. These were hits from call 1 that my context did not show.
3. A read of `pattern/PATTERN-test-stand-ins.md`. I needed the background rule to judge the hand-built scope in the subtest.
