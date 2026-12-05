---
verdict: APPROVED
---

No finding survives consolidation.
All four lenses (code-correctness, code-affected-set, code-tests, code-scope) returned no findings, and the handler's holistic review found none either.

## Focus entries settled

- `kindNamed` matching on `String`: each kind type's `String` indexes the same `*KindNames` slice that `kindsOf` enumerates (`internal/langtable/langtable.go:153-177`).
  So every kind's `String` is its declared name, the `none` kinds included, and no kind type has a formatted fallback.
  The parse accepts and refuses exactly the names the replaced `slices.Index` lookup did.
- Refusal text: the `want one of` list is built in kind order from the same names, so its text and order are unchanged for all six concerns.
  `kindsOf` yields only `K(0)` to `K(len(names)-1)` over non-empty literal slices, so no entry is empty or out of range.
- Allowlist: production now reaches `ScopeKinds`, `RedFirstKinds`, `ExtrasKinds`, `BuildCacheKinds` and `kindsOf` through `Parse` from the shipped-table loaders.
  `RequireNoStale` (`internal/testkit/scankit/scankit.go:270`) would fail on the removed entries, so dropping them is forced.
  No `internal/langtable` entry is left in `cmd/lym/testonlycode_linux_test.go`.
- Scope: the board entry's Idea names "a production path that does run use the lists" as one route.
  The `kindNamed` signature change is what that route takes, and the old doc comments ("so a registry can check that it covers each") go stale once the parser reads the lists, so rewriting them is forced.
  The test file changes only in `testOnlyCodeAllowed`, as the parent's added entry requires.
  The `Root-Cause:` trailer names the defect the diff removes: the two farm lists had no production caller and no allowlist entry.
- Merge danger: the diff changes no record, board or config format and pushes nothing outward, so `two-way` holds.
  A defect here would surface as a failed parse of the shipped table in every consumer that loads it.
  `langtable` names the module that breaks, so it fits the one-word line.
  Every claim in `_lym/landing/summary.md` is borne out by the diff.

## Rejected

- Blast radius `langtable` names less than the gate and farm consumers a parse failure would reach: rejected, because the spec asks for one word naming what breaks, such as a module. The module whose parse would fail is `langtable`, and every downstream failure flows from it.
