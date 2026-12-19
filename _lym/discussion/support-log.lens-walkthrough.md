```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each decision's mechanism on one concrete case and checked the end state against the decision's stated purpose.

**Findings**

- **MEDIUM — Acceptance criteria D1 vs D1 (bashlookup).** The D1 criterion requires fewer top-level tests in every package, which contradicts D1's "fold only" for `bashlookup`.
  - Evidence: walking `bashlookup` through the cut, it has two tests, `TestIsReadOnlyLookup` (already a table) and `TestLineRangeFile`, plus `TestMain`. They cover distinct behaviours with nothing to fold.
  - Meeting the criterion means deleting a test that guards its own rule, which breaks the done-when "no rule is left untested".
  - The criterion needs a `bashlookup` exception, or a "not more" bound for it.
- **MEDIUM — D2 and D6 (rows over another module's answer).** The rows these decisions ask for would add stand-ins that `PATTERN-test-stand-ins` forbids, and D4's bound covers rigs only, not rows.
  - Case: `TestCheckStart_RefusesATentThatCanReadCredentials` is deleted as a re-check of `internal/tenting`'s probe, and "the shuttle decision over that package's answer stays as a row".
  - That row's input is a hand-built `tenting` check result. The same goes for the D2 pure functions fed hand-built `reedengine.StatusResult` values or `shellguard` rows.
  - The PATTERN says a test never hand-writes another module's output, and "No change adds a stand-in this rule forbids". The inventory lists "Values fed to pure functions" as an open operator question, so the strict rule still holds.
  - The record should either extend D4's bound to rows (inputs built through the owning module's real code, or the existing hand-built values reused but no new ones) or raise the question to the parent.
- **LOW — D5 criterion (`tier1` process count).** Running "every rendered hook command under `sh`" could start more processes than the eight narrow tests did, so this criterion and D5's purpose can pull against each other.
  - Case: the `claudeengine` hook table gets one row per rendered command. The old tests each ran one command, but the renderer may produce more commands than those tests covered, so the count of 82 could rise.
  - The criterion "not above its before figure" would then force dropping rows, while D5 asks for every command.
  - The record should say which wins, or bound the table to one row per hook kind.
- **LOW — D7 (counting method).** The before figures count `TestMain` as a top-level test: `grep '^func Test'` matches it in every package, giving `bashlookup` 3.
  - This is harmless if the after figures use the same grep, but the record does not say they must.

**Decisions walked**

- **D1**, case `bashlookup`: purpose met by the decision itself, broken by its acceptance criterion (finding 1).
- **D2**, case: the attach disposition becomes a pure function, with outputs-present as an input and `soleFinishedCandidate` kept. The loop's read feeds the function, and the verdict returns at the audited site. Purpose met, apart from the stand-in source of the row inputs (finding 2).
- **D3**, case: the wait classification move excludes the negative verdicts, so no new return site appears in `wait.go` and the enforcement test passes unchanged. Held.
- **D4**, case: the root package's specialised wrappers fold into `fakeReed` and `fakeEngine` options. Met.
- **D5**, case: the gated-run flow uses `StartGated`, `Run.Wait`, `Attach` and `AttachGated`, all exported, so the flow can drive only the exported surface. Met. The hook table carries the process-count tension (finding 3).
- **D6**, case: the deletion of `TestCheckStart_RefusesATentThatCanReadCredentials` and its replacement row. Purpose at risk (finding 2).
- **D7**, case: `codexengine`, 26 processes before, read from the same `package_costs` field after. Met, with the counting caveat (finding 4).
- **D8**, case: the root `doc.go` names `TestProviderSeamImportRule`, which is kept, so nothing needs changing. Met.

**Tool calls**

- One grep of `bashlookup`'s test functions and the `Runner.Attach`, `StartGated` and `StartSession` declarations. My context had the counts, not the test names, and lacked whether those flow entry points are exported.
