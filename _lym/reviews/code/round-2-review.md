---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "plugins/ly/skills/board/SKILL.md:283 now reads that a waiting issue, as `lym board intake rules` says, is refused by `import` and by `close` from the intake agent's strand; the off-the-board rule stands only in contracts/specs/board-intake-spec.md:17."
  - id: F2
    status: resolved
    answer: "contracts/orchrole/orch-role.md:393 now points at the `user` note rule of `lym board policy notes`, naming the verb."
  - id: F3
    status: resolved
    answer: "pattern/PATTERN-autonomy-table.md:42 now names the orch's role text, the board-policy skill, its topic specs and the intake spec; the shorter wording covers every text that holds rules naming a row."
  - id: F4
    status: resolved
    answer: "_lym/landing/summary.md now reads `**Blast radius:** agents`."
  - id: F5
    status: resolved
    answer: "Each board-policy spec-name constant in contracts/specs/specs.go now states what it names in the file's own terms, in two sentences, without leaning on another symbol."
---

Every prior finding is resolved, and this incremental round raises no new finding.

The fix commits change six files: `contracts/orchrole/orch-role.md`, `contracts/specs/specs.go`, `internal/boardcli/cli.go`, `internal/heddleengine/shipped.json`, `pattern/PATTERN-autonomy-table.md` and `plugins/ly/skills/board/SKILL.md`.
`go build` and `go vet` pass on `internal/boardcli`, `contracts/specs`, `internal/heddleengine` and `internal/stopclass`.

On the focus directives:

- **Pointers to moved rules.**
  Every shipped text that points at a moved rule names its verb:
  `orch-role.md` lines 307, 327 and 393, `role-triage.md`, `role-intake.md`, `autonomy-kind-intake.md`, `beam-template-intake.md`, the `lym-orch-rules` entry in `shipped.json`, and the board-policy index.
  A grep for "board policy" and "board-policy" across `plugins`, `contracts/orchrole`, `contracts/stencils` and `internal/heddleengine` finds no pointer left that describes a rule without naming its verb.
  Line 301 of `orch-role.md` still names the `board-policy` skill. That is correct, since the skill still exists and its index points at the topics.
- **Copies of moved rules.**
  `ly:board`'s Intake section now holds only verb mechanics: the refusals, what the strand's `list` and `start` print, and `vetted_comments` with the comment count the intake rules define.
  The skill still says that `list --full` and the body leave out lym's own pointer comments, at line 274. That is a fact about the verbs' output, not the vetting rule, and the phrase row for "pointer comments included" does not match it.
  No other shipped skill restates the go-ahead, note or intake rules.
- **Autonomy-table rule.**
  The rule at line 42 now covers the topic specs and the intake spec.
  The specs name rows by id and point at `lym beam autonomy`, and none of them names a level.
  This is not a defect.

The `"policy"` skip in `cli.go`'s `PersistentPreRunE` exempts only the bare group, so the topic verbs still resolve the location that `specHubOf` reads.
