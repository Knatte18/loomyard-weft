```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I traced what each change forces outside the lines it touches.

**Affected sets**

| Change | What reads or asserts it | Covered |
| --- | --- | --- |
| New specs `board-policy-{notes,tasks,benches,operator-word,session}-spec`, `board-intake-spec` | `specs.go` registry; `specs_test.go` names and relpaths; the `jobtexts_test.go` scan reads every registered spec | yes |
| `board-policy.md` cut to an index | heddle `doc.go:46`, `target.go` description, `PATTERN-heddle-instructions.md:43`, `docs/overview.md:641`, `jobtexts_test.go` (still reads the file) | yes |
| | `contracts/orchrole/orch-role.md:393` points at "the board policy's `user` note rule", which now stands only in `board-policy-notes-spec` | **no** (F1) |
| | `pattern/PATTERN-autonomy-table.md:42` scopes its no-restating-cells rule to the role text and the board-policy skill; the rules that name rows now live in specs | **no** (F2) |
| Settlement-table enforcement paths (`stopclass/actions.go`) | `levelscan_enforcement_test.go` (checks each named file exists, and they do); `docs/overview.md` table, held by `TestOverviewAutonomyTable_MatchesTheRenderer`; `PATTERN-autonomy-table` | yes |
| `role-intake.md` vetting text moved to the intake spec | `orch-role.md:51` pointer still valid; `autonomy-kind-intake.md`, `beam-template-intake.md` and the ly:board `SKILL.md` all point at `lym board intake rules`; `docs/overview.md:567-573` describes behaviour and stays true | yes |
| Dropped role-intake rule "run no `lym board intake` verb but `start` and the vetted `import`" | Restated in the spec's "For every reader" (only the agent runs `list --full`, `import` and `close`; the vetted import is the exception) | yes |
| Orch-role "a question is never a go-ahead" | Operator-word spec; the phrase row in `jobtexts_test.go`; the orch-role pointer | yes |
| `board-policy.md` "Entries a run holds" and the chat-decision rule | Operator-word spec; the session spec names the orch of the task's worktree | yes |
| Build ban moved to `lym-build-places` | Both edit directives drop it alike (engine parity holds); `orch-role` copy removed; `store_test.go` row; `jobtexts` phrase row; `placement-rules.md:13` (`agents-file` reaches every agent); no other doc states it (grep) | yes |
| New verbs `lym board policy &lt;topic&gt;` and `lym board intake rules` | `boardcli/doc.go`; `picklists.go` header; `shellguard/readonly.go` deliberately leaves them out (stated in the summary); intake agent is not launched read-only (`intakeagent/agent.go:178`), so it can run `intake rules` | yes |
| `docs/research` preamble and README outcome | Match what landed: `lym board intake rules`, `lym board policy operator-word`, `lym-build-places` | yes |
| Commit messages | All three describe their change; no `Pattern-Departure:` trailer is needed | yes |
| Declared PATTERN changes | None rendered in the directive, so nothing to check | n/a |

**Findings**

- **F1**
  - Severity: LOW
  - Class: consistency
  - Location: `contracts/orchrole/orch-role.md:393`
  - Summary: the orch role points at "the board policy's `user` note rule". That rule now lives in `board-policy-notes-spec`, printed by `lym board policy notes`. The pointer names neither the verb nor the spec, so it reaches the rule only through the skill's index. PATTERN-one-job-text says "A pointer names the fragment, the verb or the spec".
  - Evidence: `orch-role.md:393`, the `user` note bullet in `contracts/specs/board-policy-notes-spec.md`, `pattern/PATTERN-one-job-text.md` Rule section.
  - Fix: name `lym board policy notes` in that line.

- **F2**
  - Severity: LOW
  - Class: consistency
  - Location: `pattern/PATTERN-autonomy-table.md:42`
  - Summary: the rule "The orch's role text and the board-policy skill restate no cell of the table" covers only those two texts. The rules that name `lym beam autonomy` rows (`note-to-task`, `note-remove-merge`, `feature-note`, `research-note`, `release-draft`, `vet-issue`) now stand in the `contracts/specs/board-policy-*-spec.md` files and `board-intake-spec.md`, which that review rule no longer names. The diff leaves the rule document behind the move.
  - Evidence: `PATTERN-autonomy-table.md:42-43`, the tasks and notes specs, and the operator-word spec's go-ahead section.
  - Fix: widen the rule to the board policy's specs and the intake spec.

**Tool calls**
1. grep for board-policy and role-intake references across contracts, internal, docs and pattern: I needed every reader of the moved texts.
2. grep for copies of the build ban and vetting text, plus `placement-rules.md`: I needed the build ban's other holders and the `agents-file` reach.
3. grep for docs listing shipped entries, the skill's verb lists, and heddle `doc.go:1-12`: I needed the docs that enumerate entries or verbs.
4. grep for the remaining "board policy" references in Go and docs: the first grep's output was cut off.
5. Read of `PATTERN-autonomy-table.md:38-60` and a grep for tests that scan `board-policy.md`: I needed the rule that governs texts naming rows.

I created no throwaway repositories.
