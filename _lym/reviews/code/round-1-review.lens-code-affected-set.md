```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change, find what calls, reads or describes it, and flag any of those the diff leaves wrong.

**Per change: the affected set, and whether the diff covers it**

1. **Triage at `full` no longer covers `feature` notes** (`triage.go`: `covered`, `sweepCandidates`, `operatorKeepsFeature`).
   - Covered: `dobbyengine/doc.go`, both tests in `intake_test.go` and `triageagent_test.go`, `README.md`, overview lines 1051–1052, 2358–2359 and 2417, and the triage-agent stencil.
   - Not covered: `internal/beamcli/doc.go:27` (F1).
   - The `beamsetting` key comment, "such as bug,enhancement", is still correct.
2. **New `feature-note` row and the narrowed `release-draft` text.**
   - Covered: `TestDecide_ActionRows`, the overview table, `board-policy.md`, `role-triage.md` and the draft-offer stencil.
   - Not covered: the Go site that offers drafts for release (F3), and the orch-role working rule at `orch-role.md:296-299` (F4).
   - `.claude/skills/board-policy/SKILL.md` is git-excluded and re-rendered, so it needs no edit.
3. **New `research-note` row.**
   - Covered: the stopclass test, the overview table and `board-policy.md`.
   - `role-triage.md` and the triage-agent stencil don't mention it. That is not stale wording, so it goes to the scope and correctness lenses.
4. **New `orch-choice` row and the orch-role fallback rule.**
   - Covered: the stopclass test, the overview table and `orch-role.md:94-103`.
   - No other copy of the old "step no row covers is taken as the `operator` cell" rule remains anywhere.
   - Not covered: the row text names `lym tender approve` (F2).
5. **`other-hub` wording in `orch-role.md:23`.** No other copy of "only when the operator asks" remains.
6. **Research follow-up note passage** (`darn-fragment-report.md`).
   - Covered: `darnengine/doc.go:33-34`.
   - The overview's description of it is inexact (F5).
   - No test asserts on the passage.
7. **Commit messages and PATTERN.** No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers are needed, and none are present. The directive declares no PATTERN changes.

**Findings**

- **F1 — MEDIUM, consistency.** `internal/beamcli/doc.go:27` still reads "At `full`, a bug, enhancement or feature note is covered whatever the key names." Since `internal/dobbyengine/triage.go:88-89`, triage adds only bug and enhancement and leaves out feature notes the operator keeps. The diff leaves this package doc wrong.

- **F2 — MEDIUM, design.** The `orch-choice` row text at `internal/stopclass/actions.go:438`, and its rendered copy at `docs/overview.md:2546`, name `lym tender approve`.
  - No such command exists: `internal/tendercli/cli.go` defines `pause`, `resume`, `revive`, `status` and `reap`, and no `approve`.
  - The operator-hands command is `lym tenter approve`, as in `README.md:173`, `docs/tenter-network.md:109`, `internal/shuttleengine/doc.go:69` and `docs/overview.md:784`.
  - The decision record's `## Idea` names `lym tenter approve`.

- **F3 — MEDIUM, design (touches `PATTERN-autonomy-table`).** The `release-draft` row text now says the row applies only to a draft that "carries no `feature` label" (`actions.go:385`). Its Go reader was not changed to match.
  - `autonomyengine/release.go:234-236` (`offered`) asks only `ActionReleaseDraft`.
  - At `full` it therefore still offers a `feature` draft to the orch under the `orch` verdict.
  - The hold exists only as prose in `autonomy-kind-draft-offer.md:11`.
  - The pattern background says "A site that acts on an action asks `Decide` and maps the verdict to its behaviour". The module acts on releasing feature drafts without asking `ActionFeatureNote`.

- **F4 — LOW, consistency.** `contracts/orchrole/orch-role.md:296-299` says "where the `release-draft` or `task-from-note` row leaves a release … to the operator, take it only on the operator's explicit go-ahead". It does not name `feature-note`, which now also leaves making and releasing such tasks to the operator. `board-policy.md:37-39` carries the rule, so this is a gap in the orch role's own list, not a missing rule.

- **F5 — LOW, consistency.** `docs/overview.md:2360` says "A landed task labelled `research` files one follow-up note". By the stencil, the writer files it during the run, before landing, and the note waits on the task (`darn-fragment-report.md:14-19`). The passage also renders only when `darn.report_dir` is set (`internal/darnengine/spec.go:245-247`), so the overview line overstates when the note is filed.

No throwaway repositories created.

**Tool calls**
1. Grepped `beamsetting`, `beamcli`, the autonomy and beam stencils, and other `task-from-note` copies for stale feature-triage wording and copies of the row text. The manifest did not cover those files.
2. Grepped for copies of the "no row covers" rule, read `orch-role.md:290-300`, and searched the overview for report-dir text and the rendered skill for the new rows. The manifest only covered `orch-role.md:75-110`.
3. Checked whether the rendered `SKILL.md` is tracked, and grepped the overview for the old fallback, `other-hub` and research-note wording, plus tests that assert on the passage. The manifest did not cover these.
