```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the fixes cover every member of each set-based finding (F1, F2, F4).

Unchecked findings: none. F3 is decision-class and was not fixed, so it is out of scope.

no findings

- **F1 (traces of the kept copy):** No `KeptDescription`, `keepDescription`, `KeepDescription`, `kept/description` or old notice wording is left in `internal`, `docs`, `contracts` or `pattern`. The only remaining `description.md` hits are unrelated test fixture paths: `internal/loomshed/darnwrite_test.go:51`, `internal/testkit/envkit/envkit.go:487` and similar.
- **F4 (docs listing hand-back lines):** No sentence that lists the Sketch line as a hand-back or landing still leaves out the empty landing. `internal/dobbyengine/landnotice.go:208` (`landNoticeClass`) says "landing for a run that landed", but an empty landing never reaches that function: `rememberRuns` matches it first. That doc was not changed and still holds.
- **F2 (instructions on `beam.land_notice`):** `contracts/orchrole/role-beams.md:56` and `pattern/PATTERN-config-layers.md:137` mention the setting, but neither says when a landing line goes. Neither goes stale.

Throwaway repositories created: none.

Tool calls:
- grep for leftover kept-copy identifiers and paths: needed to rerun F1's search over the whole repository.
- grep for Sketch-line hand-back and landing enumerations: needed to rerun F4's set search beyond the sites the review named.
- grep for `land_notice` in markdown and for "asks for nothing" or "reads on" in contracts: needed to rerun F2's search over every instruction file.
- grep of the `land_notice` lines in `role-beams.md` and `PATTERN-config-layers.md`: needed to read the two hits that search found outside `orch-role.md`.
- grep for "ended without landing" lines that also say hand-back: needed to catch F4 enumerations worded without "Sketch line".
