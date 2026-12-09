```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each hunk of the diff to the goal points of the decision record.

**Per change:**
- **C1** — `internal/agentconfig/template.yaml`: `board-policy` added to `board-tidy`, `raddle` and `triage`. Traces to G1.
  Raddle and triage pick recipes, profiles and bundles (`raddle-template-agent.md` Step 3; `role-triage.md:43-44`).
  Board-tidy picks none, and its stencil forbids filing or promoting a task (`beam-template-board-tidy.md:49`).
  It is licensed anyway: the entry's "What is wrong" bullet names board-tidy among the roles that lack the policy (`decision-record.md`, Goal, first bullet).
- **C2** — `contracts/orchrole/role-triage.md:44,58`: `ly:board-policy` becomes `board-policy`. Traces to G2.
- **C3** — `contracts/stencils/darn/darn-template-write.md:100`: the `depends_on` / `lym board set-deps` note line. Traces to G3.
- **C4** — `contracts/stencils/loom/loom-template-plan.md:68`: the same line for a card's note. Traces to G3.
- **C5** — `internal/shuttleparity/seats_test.go` `addSkills`: installs a bare project skill name. This is forced by C1.
  The seat and producer parity tests expand each role's skills from the template (`seats_test.go:270-283`, `producers_test.go:663-675`).
  `board-policy` on triage, board-tidy and raddle would otherwise hit the old `Fatalf` for a name with no colon.

**Per decision:**
- **G1** (load `board-policy` in every role that picks a recipe, profile or bundle): built by C1, with C5 forced.
  None of the roles the diff leaves out picks one:
  - `intake`: grep finds no recipe, profile or bundle in `internal/intakeagent` or any intake stencil.
  - `discussion`, `plan` and the parts stencils: no profile or recipe picks (grep over `contracts/stencils/loom`).
  - `agent`: the operator-started agent acts only on the operator's word (`operatoragent-template-start.md`).
  - The prime's board session already loads the policy through reed's shortcut, the target of the reinterpretation in `internal/reedengine/reinterpret.go`.
- **G2** (fix the retired name): built by C2.
  The other `ly:board-policy` uses are the rename handling (`internal/agentconfig/reinterpret.go:21`, `internal/reedengine/reinterpret_test.go:29-30`, `internal/agentconfig/reinterpret_test.go`).
  Arbitrary skill strings in tests (`claudeengine/command_test.go:577`, `shuttlecli/cli_test.go:981`) and research reports under `docs/research` make up the rest; none is a live prompt.
- **G3** (the writer's and the card's note-filing lines get the `depends_on` rule): built by C3 and C4.
- **Added after Discussion entries:** the record has none.

**Findings:** none. Every change traces to a goal point or is forced by one, and every goal point is built.

Outside this lens: `docs/overview.md:564` still lists only the orch and the board session as sessions that follow `board-policy`. That stale doc belongs to the affected-set lens.

Tool calls: none. Created no throwaway repository.
