```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. I traced each of the diff's changes to a goal point of the amended board entry. The record holds no `Added after Discussion` entries.

**Decisions (goal points under `## Goal`)**
- G1: Make rank 2 (brief rubric for the Code-Bouncer seed and judge). Keep the finding classes and a one-line list of the dimensions.
- G2: Make rank 3 (a `permissions.deny` entry per unused agent type), after checking it in one launch. A cut whose mechanism fails is left out and named in the change description.
- G3: Make rank 4 (drop the PATTERN index from the judge). The reviewer and the fixer keep the constraints.
- G4: Make rank 6 (no `scribe:prose` in the bouncer passes).
- G5: Make rank 7 (the hand-back `Your parent` for judge, seed, verify, gate fixer, fix-reviewer and conflict).
- G6: Make rank 8 (drop the PATTERN index from the gate fixer). The fixer keeps the constraints.
- G7: Make rank 9 (`includeGitInstructions: false`), after checking it in one launch.
- G8: Make rank 10 (drop the run-parent block for code-burler-review, code-burler-fix, describe, fixer and weaver).
- G9: Make rank 11 (leave the nicknames section out of run worktrees' `CLAUDE.local.md`).
- G10: Make rank 12 (the bug and drift passages render only where they apply).
- G11: Leave out ranks 1, 5 and 13.
- G12: Set the study's `status` and `outcome` to what landed.

**Changes → decision**
- C1: `loom-rubric-code-review-brief.md`, its registration in `stencils.go`, the `rubric_stencil` switch in three recipes plus their comments, the full rubric's banner, and the `rubric_test.go` row → G1.
- C2: `pattern-directive-judge.md` loses the overview, plus the `pattern` doc and comments, `pattern_test.go` rows, and the `bouncer_judge_test.go` change → G3.
- C3: `pattern-directive-fixer.md`, `RoleFixer`, the gatefixer switch to `RoleFixer`, and the `gatefix-frame-cold.md` step 2 rewording → G6. Step 2 is forced by the new directive.
- C4: `agentconfig/template.yaml` gives bouncer-judge and bouncer-seed `[]` → G4.
- C5: `HandBack` for the bouncer seed, judge and verify, gatefixer, mergeresolve and the fixreview `parentForm`, plus the handback banner and comments → G5.
- C6: the run-parent stencil split, `parentdirective.Ask`, `seatengine.ParentForm`, and `Ask` for the burler review and fix tables, describe, the landing fixer and the weaver, plus tests and docs → G8. The split is forced by G8.
- C7: `settingsDoc.IncludeGitInstructions`, the doc, the settings test assertion, and the golden JSON (only the new key, checked across all 16 entries) → G7.
- C8: the darn fragments, the template markers, `DarnInputs.ExpectationSealed`/`BugEntry`, `conditionalPassage`, `darnwiring` `expectationSealed` and the labels read, the `hubfixture` board config seed, and the `spec_test` row → G10. The fixture seed is forced by C8.
- C9: the study preamble and the README index entry → G12.
- C10: the PATTERN judge directive also reaches the Plan, Discussion and Harden Bouncer judges, because `RoleJudge` is one directive for every perch. The study's rank 4 names only `code-bouncer-judge`. This counts as part of G3, but it goes beyond the role rank 4 names (F3).

**Decision → changes**
- G1: C1
- G2: none; rank 3 is left out unchecked (F2)
- G3: C2, C10
- G4: C4
- G5: C5
- G6: C3
- G7: C7, without the launch check (F1)
- G8: C6
- G9: none (F4)
- G10: C8
- G11: no change touches ranks 1, 5 or 13 (as required)
- G12: C9

**Findings**

F1 — severity BLOCKING, class `decision`
- Location: `internal/shuttleengine/claudeengine/settings.go:272-275`
- Summary: Rank 9 was made without the one-launch check the entry demands for an untested mechanism.
- Evidence: decision-record.md `## Goal` bullet "check it in one launch before relying on it". summary.md:48-49: "Rank 9 relies on Claude Code's documentation alone, for the same lack of a launch".
- Fix: the run's parent either gets the launch done and the result named in the change description, or drops `includeGitInstructions` and names rank 9 as left out unchecked.

F2 — severity MEDIUM, class `decision`
- Location: `docs/research/tokens/setup-context-2026-12-09/report.md:13` and `docs/research/README.md:503`
- Summary: Rank 3 was never checked in a launch, and the left-out reason it records is "waits on a launch". The entry asked for the check. That leaves a mechanism unchecked rather than shown to fail, and the change makes no `permissions.deny` attempt.
- Evidence: decision-record.md Goal bullet; summary.md:44-47.
- Fix: defer to the run's parent, who gets the launch done or rules the omission.

F3 — severity LOW, class `scope`
- Location: `contracts/stencils/pattern/pattern-directive-judge.md:7-18`
- Summary: Rank 4's cut also drops the inlined PATTERN index from the Plan, Discussion and Harden Bouncer judges. The study's rank 4 names `code-bouncer-judge` alone, and the entry asks for section 6's cuts.
- Evidence: report.md:253 (roles `code-bouncer-judge`); summary.md:54 (the writer names the wider reach).
- Fix: keep the overview for non-code judges, which takes a role or stencil split, or get a parent ruling that accepts the wider reach.

F4 — severity MEDIUM, class `decision`
- Location: `docs/research/tokens/setup-context-2026-12-09/report.md:13-14`
- Summary: Rank 11 is in the entry's ranks to make ("ranks 2, 3, 4 and 6 to 12", "lie in lym's hands"), but no change makes it. The writer's reason is that the nicknames text is hub heddle config, read by the board session too. That deviates from the amended entry without a recorded ruling.
- Evidence: decision-record.md Goal; summary.md:51-52. The repository's code holds no nicknames text; it lives in hub heddle data placed by heddle.
- Fix: defer to the run's parent, who either rules rank 11 out or has its placement changed through heddle outside this diff.

No throwaway repositories were created.

Tool calls:
1. grep for nicknames and heddle placement in `internal`, `contracts` and `cmd`: my context did not show whether rank 11's text lives in lym's code or in hub data.
