```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing the diff to the board entry's goal points. The answer key is a decision record alone, and it has no `Added after Discussion` entries.

**Changes and the decision each traces to**

| Change | Traces to |
|---|---|
| C1. New `llm-credit` row: `llmCreditRow`, `llmCreditLinePattern` and `anyLetterCase` in `internal/shellguard/llmcredit.go`, plus its entry in `rows.go` | D1, D2, D5, D6, D7 |
| C2. Steer and notice constants in `llmcredit.go` | D3, D4 |
| C3. `commitCommandPattern`, including a commit after closed heredocs | D1, D2 (heredoc in the same command) |
| C4. `gitCommitCommandIn` extracted from `amendCommandPattern` in `amend.go` | "Built like the `--amend` row". Forced by C3. The amend pattern renders to the same string. |
| C5. `afterClosedHeredocsPattern` extracted into `heredoc.go`, with the caller and comment trimmed in `rows.go` | Forced by C3. The shell-edit pattern renders to the same string. |
| C6. Row comment stating what passes and what is falsely denied | D10 |
| C7. `doc.go` paragraphs on the row and its heredoc reading | Forced by C1 and C3 |
| C8. Rows in the existing `TestRows_PatternsDenyAndAllow` tables | Tests of C1 and C3 |
| C9. Claude settings counts (14 to 15, 12 to 13) and the per-row entry check | Forced by C1, D5 |
| C10. Two Codex `guardCases` rows | Test of C1 on Codex, D5 |

No change traces to none.

**Decisions and the changes that build each**

| Goal point | Built by |
|---|---|
| D1. Refuse a `git commit` holding a named `Co-Authored-By` line or a `Claude-Session` line, any letter case | C1, C3 |
| D2. Cover `-m`, several `-m`, and a heredoc in the same command | C1, C3; one row each in C8 |
| D3. Steer: make the same commit again without the line | C2 |
| D4. Notice: a commit message carries no such line | C2 |
| D5. Every session, the orch included, on Claude and Codex | C1 through `SwitchNone`, which both engines map to always installed and always announced; C9, C10 |
| D6. A line naming a person passes | C1; `person_line` rows in C8, and one in C10 |
| D7. A mention without a commit passes | C1, C3 as two ANDed patterns; `log_grep`, `grep_after_a_log_of_commits` and `echoed_commit` rows in C8 |
| D8. `Created using` block unchanged | Kept: no landing file is in the diff |
| D9. No git hook, `core.hooksPath` or git config change | Kept: none is in the diff |
| D10. No reading of a message file; say in the row's comment that `-F` and script commits pass | C6 (`llmcredit.go:27-28`); `message_file` row in C8 |
| D11. Check shipped text for an instruction to add such a line, and remove it | No change needed. The inherited searches of the repository, `contracts` and `plugins` show none. The only shipped mentions, `contracts/specs/loom-final-summary-spec.md:26` and `:56`, forbid the line. The change description states this outcome. |
| D12. After deployment, the loomyard orch asks `ten:orch` to remove its local hook | None, correctly: it is the orch's step after deployment, not part of the diff |

**Judged and not raised**
- Refusing a heredoc-written message file followed by `git commit -F` does not conflict with D10. The line stands in the command text, which D1 and D2 cover, and no file is read.
- Matching `--trailer` falls under D1's "command text holds" the line.

**Findings:** none.

**Tool calls:** none. No throwaway repository was created.
