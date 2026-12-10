```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change in the diff, find everything outside its lines that the change makes wrong.

**Per change, the affected set and whether it's covered**

1. **`joinCap` const removed, local `joinCap` and new `joinMargin` added** (`detachfront_integration_test.go:62-84,511-517`). The set is other uses of `joinCap` or "join cap" in code, docs and `pattern/`. Covered: the only uses are the new local at `:516-517`. The figure "4 s join cap" survives in the study report at lines 186 and 276, which is a measurement report and is not flagged.
2. **`//lym:only parent-align finalize` on the four farm-rig tests.** The set is the marker parser (`internal/impactset/only.go:35-38`), the gate keys it names (`internal/gateslot/template.yaml:42-43`), the rule documents (`pattern/PATTERN-test-speed.md`, `impactset/doc.go:68`), and any list or doc naming the four tests. Covered:
   - Each marker sits in the comment block directly above its `func Test…` line, as the parser requires.
   - The keys exist, and `cmd/lym` already uses the same pair.
   - The rule is added to `PATTERN-test-speed.md`.
   - The tests are named only in their own files and in measurement reports under `docs/research`.
   - One part is not covered: the section heading the new bullet sits under (see finding 2).
3. **Timeout row unit 3s → 1s** (`test_integration_test.go:1094-1095`). The set is the row's comment, the sibling 1s row in `TestGateTest_FailureAndObserverFlows` (`scopes_integration_test.go:908`), and the description in the change summary. Covered: the comment was changed with the unit, and no doc quotes the row's unit outside the measurement report.
4. **`TestRunBuild` split units** (`tierrun_test.go:263-297`). The set is `gateslot.BuildTimeoutLine(unit)` at `:310`, which now gets each row's own unit, and the `Loosened-Check:` trailer on `d0078f42f`. Covered: the trailer follows the `name — change — cause` shape the repository's earlier reviews use (`docs/research/weaver/bench-2026-11-27/reviews/weaver-gate-test-map-mode.md:30`), and the cause is a measured failure (call A01).
5. **Study preamble `status: acted-on` and new outcome, plus the index entry** (`report.md:7-10`, `docs/research/README.md:473`). The set is `PATTERN-research-preamble`, the README's field definitions (`README.md:27-30,35-37`) and `cmd/lym/researchpreamble_test.go`. The status is allowed, the index outcome does not open with the status word, and the rest of the report is unchanged. Not covered: the outcome field's content rule (see finding 1).
6. **New bullet in `pattern/PATTERN-test-speed.md`.** The set is `PATTERN.md`'s `PATTERN-test-speed` entry and the sibling bullets of the section. The index entry needs no change. Not covered: the section heading (see finding 2).
7. **Commit messages and departures.** The range has no `Pattern-Departure:` trailer. The one `Loosened-Check:` trailer is item 4. The commit messages match the diff.

**Findings**

1. **LOW, consistency.** Location: `docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md:9-10` and `docs/research/README.md:473`.
   - The new `outcome` names what was done but carries no landing commit or slug.
   - `docs/research/README.md:30` defines `outcome` as "what was done because of the study, each item with its landing commit or slug".
   - Every other `acted-on` entry carries one (`README.md:45,47,54,56,61`).
   - Fix: add the task's slug to both outcome texts, for example "(`gatecli-task-gate`)" after "(ranks 1 and 4)".
2. **NIT, consistency.** Location: `pattern/PATTERN-test-speed.md:174-177`.
   - The new bullet on gatecli's farm-rig tests sits under the heading "Slow whole-repository checks carry `//lym:only`" (`:163`).
   - The rig tests are not whole-repository checks, so the heading no longer describes every bullet under it.
   - Fix: widen the heading, for example "Slow checks carry `//lym:only`".

No throwaway repositories created.

Tool calls:
1. Grep for other references to the four marked tests and to `joinCap`, plus the `parent-align` and `finalize` key definitions; my context held neither the repository-wide references nor the key template.
2. Grep for the `Loosened-Check` trailer format; my context lacked its definition and precedent.
