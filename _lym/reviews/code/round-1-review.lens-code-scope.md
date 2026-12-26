```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff to the goal points of the decision record (lens code-scope).

**Decisions.** The record has no `Added after Discussion` entries.

| Id | Goal point | Built by |
|---|---|---|
| G1 | Render a passage only where the run can meet its case, judged at render time from profile, labels and language rows | C1, C2, C3, C4 |
| G2 | Candidates: measurement rules, .NET lines, test rules in a report-only run | C1 (measurements), C2 (.NET), C3 (tests) |
| G3 | What cannot be known stays; an entry that asks for gate measurements gets the rules whatever its profile | C1 and C3, in part: findings 1 and 2 |
| G4 | Drop or weaken no rule; reword none beyond the split | Held in the stencil text: each remaining sentence is unchanged, bar the period and conditions the split needs |
| G5 | Word count before and after for a study, a Go change and a bug | Present in the change description, whose text is outside this review |
| G6 | The bench is not part of this | Not built, as asked |

**Changes**

| Id | Change | Traces to |
|---|---|---|
| C1 | `mayAskForMeasurements`, the optional measurement fragment and the `.measurements` condition | G1, G2, G3 |
| C2 | `names_empty_invocations` in both list heads, `Config.NamesEmptyInvocations`, `DarnInputs.NamesEmptyInvocations` | G1, G2. It keys on the tier's counter, not on a language row. The gate line these texts explain is printed only for that counter, so this is no finding. |
| C3 | `onlyWritesReport`, the `test_rules` marker, and the two test fragments moved out of the template | G1, G2 |
| C4 | `EntryLabels`, `Vocabulary` and the `boardengine.HubConfig` read in `wireDarn` | Forced by C1 and C3 |
| C5 | `namesEmptyInvocation` moved from `gatecli` to `langtable`, with `Tier.NamesEmptyInvocation` | Forced by C2: gate and prompt read one fact |
| C6 | `gate.yaml` loaded for an ungated writer too | Forced by C2, except its new failure: finding 3 |
| C7 | `ConditionalPassageStencils` extended, so preflight still reads each fragment | Forced by C1 and C3 |
| C8 | `seats.go` stand-in value | Forced by C2 |
| C9 | Tests in `spec_test.go` and `wiring_darn_test.go` | Forced by C1 to C3 |
| C10 | `doc.go`, stencil comments, `stencils.go` comment | Forced by C1 to C3 |
| C11 | Outcome of `cherny-workflow-study.md` and its index entry | Forced by PATTERN-research-preamble |

No change is without a trace.

**Findings**

1. **BLOCKING, `design`**, `internal/darnengine/passages.go:22` (`mayAskForMeasurements`).
   An entry that asks for gate measurements loses the measurement rule when it is labelled only `bug`, `enhancement` or `feature`, has no `gate` label and its run writes no report.
   - G3 says such an entry "still gets the measurement rules, whatever its profile", and that a passage stays when its irrelevance cannot be known.
   - Labels do not show what the body or a later `Added after Discussion` entry asks for. An `enhancement,testkit` entry that asks for test times per package is one such case.
   - The change description admits the gap: "An entry labelled only as a change, with no `gate` label, that still asks for gate measurements gets no measurement rule."
   - Fix: keep the rule unless the entry's text also rules the case out, or keep it for every entry.
   - Evidence: `passages.go:22-28`; `_lym/discussion/decision-record.md`, `## Goal`, third bullet; `_lym/landing/summary.md`, "The labels are trusted".

2. **MEDIUM, `design`**, `internal/darnengine/passages.go:32` (`onlyWritesReport`).
   For a run with `darn.report_dir` set, `research` as the only type label is taken as proof that the run changes nothing but its report.
   - The report passage allows for more: "in a run whose task asks for no other change, the finished branch changes the report and its index entry alone".
   - A research entry whose body also asks for a code or test change therefore loses `## Test economy` and `## Loosened checks`. The change description admits this for a study whose scope grows.
   - The dossier half is sound, since that run may commit nothing.
   - Against it: G2 names this candidate and G1 allows judging by labels, so the handler may weigh it lower.
   - Evidence: `passages.go:32-37`; `contracts/stencils/darn/darn-fragment-report.md`, first section.

3. **LOW, `scope`**, `internal/loomcli/darnwiring.go:369-375`.
   A `gate.yaml` that is present but does not load now fails the prompt of an ungated writer, which it did not before.
   - No goal point asks for a new refusal. G3 points the other way: an unknown keeps the passage, as the code already does for an absent file.
   - Fix: for an ungated writer, treat any load error as "keep the lines".
   - Evidence: the condition `gateFixed || !gateCfgAbsent`; the old code loaded the config only under `if gateFixed`.

**Tool calls:** none. No throwaway repository was created.
