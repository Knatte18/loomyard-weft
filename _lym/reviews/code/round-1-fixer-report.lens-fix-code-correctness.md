```yaml
lens: fix-code-correctness
outcome: reported
```

Lens fix-code-correctness: no findings.

What I traced:
- **`costLines`, new first-match rule:** I ran it on four cost lines.
  - `"5 runs; the cell rests on 2 runs"` with 2 parts: the first match is `5`, which is not `2`, so it reports cost-runs. That is correct.
  - `"2 runs of two arras parts"` (the fixture) with 2 parts: passes.
  - `"1 run: …"` (the `loomcli` test) with 1 part: `runs?` matches `1 run`, so it passes.
  - An empty line: the `line == ""` case fires first, so the `match != nil` guard is never reached.
- **`slices` import:** still used elsewhere in check.go, so it is not orphaned.
- **`partCount` detail:** the format string still takes three `%d` arguments for three verbs, and it now reads "past the bound of 3".
- **Callers and tests:** no test or caller anywhere in the repository asserts the old cost-runs or parts-over-bound detail text, so changing the wording breaks nothing.
- **New test row:** the fixer's red check showed it fails under the old any-match rule (`findings = []; want [cost-runs]`), so it covers the defect.

Throwaway repositories created: none.

Tool calls:
- One grep over the repository for the old detail texts ("states no run count", "cannot merge into another"). My context did not show whether any test or file outside raddleparser asserts them.
