```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. It traces each change in the diff to the board entry's goal points and checks for unrequested or missing scope.

**Decisions** (answer key is the decision record alone; it has no `Added after Discussion` entries):
- **D1**, the board entry's `## Idea`: `lym gate report` reads the kept gate fixer records of this machine's runs and shows fixer time, hand-backs and timeouts beside each gate run.

**Per change:**
- **C1, fixer section in `lym gate report`** (`internal/gatecli/report.go`: `readSlugFixers`, `reportedSlugs`, `fixerSection`, the `fixers` and `fixer_findings` envelope keys, the in-hub gate in `runReportVerb`) → D1.
  - The fixer row carries time (`seconds`, `timed`), hand-backs (`handed_back`) and timeouts (`timeouts`).
  - "This machine's runs" is held by taking the slugs from this machine's run records.
- **C2, the `reportengine.ComputeSlugFixers` tally** (per slug and row, across tags and records branches, deduped by strand, filtered by `since`) plus the `SlugFixers` type → D1.
- **C3, `ComputeFixers` refactor** (`readRunFixers` becomes `readKeptFixers` returning records per row; `sortedKeys` helper) → forced by C2, which shares the records reader.
  `ComputeFixers`' output is unchanged.
- **C4, `reportKeeps` extracted from `runReport`'s filter** → forced by C1: `reportedSlugs` must apply the same slug and `since` filter as the rows.
- **C5, docs**: the report's help text, `internal/gatecli/doc.go`, the `report.go` file header, `internal/reportengine/doc.go`, the `fixers.go` header and `docs/overview.md` → forced by C1 and C2.
- **C6, tests**: `TestGateReport`'s fixer pass-through assertion, the `reportedSlugs` subtest and `TestComputeSlugFixers` → forced by C1 and C2.
- **C7, commit `a26de6da4`**: comment line breaks only → forced by C5.

**Per decision:**
- **D1** ← C1 and C2, supported by C3–C7.
  "Beside each gate run" is met as a separate `fixers` list per slug and run row, placed after the gate rows in the same envelope.
  It is not a column on each gate-key/host row.
  The change description's design decision explains why: one gate row is keyed by gate key and host, so folding fixers into it would count a slug's fixers once per host or key.
  The goal's substance (time, hand-backs, timeouts per slug's runs, in `lym gate report`) is delivered, so I record no gap.

**Findings:** none. Every change traces to D1 or is forced by a traced change, and D1 is built.

**Tool calls:** none made; the inherited context held the diff, the decision record, the board entry and the change description.

**Throwaway repositories created:** none.
