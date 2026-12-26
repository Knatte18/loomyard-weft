```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness review of `e779db993..HEAD`, by hand-tracing each changed function and branch. I ran no tests.

**Cases run**

| Function or branch | Case | Result |
|---|---|---|
| `mayAskForMeasurements` | nil labels, or entry not on the board | keeps the rule, correct |
| | zero `Vocabulary`, or no `research` type | keeps, correct |
| | `gate` label; hub-added type; dossier; report dir | keeps, correct |
| | `enhancement,testkit`, body asks for test times per package | drops the rule, **wrong (F1)** |
| `onlyWritesReport` | dossier | true, correct: that run may commit nothing |
| | report dir with nil labels or zero vocabulary | false, rules stay, correct |
| | report dir, `research,enhancement` | false, correct |
| | report dir, `research` only, body also asks for a code change | true, **wrong (F2)** |
| `typeLabels` | no types; duplicate `research` | nil, or an unequal slice; both keep the rules |
| `makeChangeList` | measurements on and off, both heads | list stays well-formed; the item 2 pointer goes with the rule |
| | stencil read failure, fill failure | returned, with the names in the fill error |
| `make-change.md` item 3 | `names_empty_invocations` on and off | "run, bar the way…" and "run."; both grammatical |
| `make-change-gated.md` | condition on and off, blank `measure_call` | correct; the .NET lines sit inside the `measure_call` branch |
| `conditionValue`, `conditionalPassage` | true and false; missing stencil | correct; a missing stencil returns an error |
| `test_rules` | both parts empty | marker is `Optional`; next heading keeps one blank line |
| `ConditionalPassageStencils` | a passage that is off and missing | preflight still refuses, correct |
| `Tier.NamesEmptyInvocation` | empty or unknown counter; `go-json`; `vstest` | false, false, true |
| `Config.NamesEmptyInvocations` | zero config; one `vstest` tier among several | false, true |
| `noTestNotice` | `vstest` with 0 tests; `go-json` with 0 | same as before the move |
| `wireDarn` gate load | absent and ungated | builds, .NET lines kept, correct |
| | absent and gated | returns `ErrConfigAbsent`, as before |
| | present but malformed, ungated | now fails the table with the config's own error; reported, not swallowed |
| `wireDarn` `MeasureCall` | gated, error from the call | assigned to the outer `err` and returned; no shadowing fault |
| `wireDarn` `HubConfig` | load failure | `entryLabels` opens the same config first and fails with its way forward |
| `buildDarn` | no labels, no vocabulary | keeps the measurement and test rules (report-dir runs included) |

**Findings**

- **F1: BLOCKING, `design`, `internal/darnengine/passages.go:22`.**
  - **Defect:** An entry labelled only `bug`, `enhancement` or `feature`, without `gate`, loses the measurement rule even when its body or an `Added after Discussion` entry asks for gate measurements. The labels do not show what the body asks for.
  - **Why it matters:** The Goal says a passage stays when its irrelevance cannot be known, and that an entry asking for gate measurements gets the rule "whatever its profile". Without it, a gated writer reads only "Run no `lym gate test` yourself", with no step to ask its parent for the calls.
  - **Evidence:** `passages.go:23-27`; `darn-fragment-measurements.md`; `darn-fragment-make-change-gated.md` item 3; decision record `## Goal`, third bullet.
  - **Fix:** Drop the rule only on a signal that rules the case out. If labels cannot, keep it.

- **F2: MEDIUM, `design`, `internal/darnengine/passages.go:32`.**
  - **Defect:** With `darn.report_dir` set and `research` as the only type label, both test rules are dropped, though the entry's body may still ask for a code or test change.
  - **Why it matters:** The report passage in the same prompt allows for this: "in a run whose task asks for no other change". Such a run could loosen a test without being told of the `Loosened-Check:` trailer, which the Code-Review rubric treats as a finding.
  - **Evidence:** `passages.go:36`; `darn-fragment-report.md`; `spec.go:224-232`.
  - **Fix:** Keep at least `loom-fragment-loosened-check` in any run that commits, or drop both only in a dossier run.

Tool calls: none. No throwaway repository created.
