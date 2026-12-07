```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change the diff makes, I looked for every caller, test, doc, stencil and rule that reads or describes it, and flagged any the diff leaves wrong.

**Per change, the set found and whether it is covered**

1. Shell-edit row steer and notice text (`shellEditRefusal`, `rows.go:103`):
   - The rendered Claude settings golden (`internal/shuttleengine/claudeengine/testdata/settings-golden.json`) is updated. Covered.
   - `settings_test.go:483,661` finds the hook through `shellRow(t,"shell-edit").Steer`, which is computed, so it follows the new text. Covered.
   - The Codex engine builds its text from the same constant (`codexSteerShellEditDeny`) and has no golden. Covered.
   - The `edit-directive.md` stencils for Claude and Codex (line 14 of each) still list only sed -i, perl -i and heredoc, redirect or tee. Not covered (F2).
   - `docs/overview.md:782` still describes the fourth guardrail with the old list. Not covered (F1).
   - The `events.jq` classifiers and the copies of the refusal text under `docs/research/...` are dated measurement reports and are exempt. They no longer match the new text, so no finding.
2. Shell-edit pattern (`interpreterWritePattern` added to `shellEditPattern`):
   - `rows_integration_test.go` has new rows for it. Covered.
   - `hookcmd_integration_test.go:489-490` and `codexengine/guards_run_test.go:80-81` only check sed -i. They stay correct.
   - `doc.go` and the row comment in `rows.go` are updated. Covered.
   - The row's `Forms` (`cmd/lym/norecoverydeny_test.go`) are left unchanged, which is right: the new route is pattern-shaped, and the field's comment says a pattern-shaped row leaves Forms empty.
3. Publish row code moved from `rows.go` to `publish.go`:
   - Everything is in the same package, so no caller changes.
   - `contracts/stencils/engineterms_test.go` keys name only `rows.go#editToolsRule` and `rows.go#steerHeadlessClaudeDeny`, both still in `rows.go`. Covered.
   - Nothing outside the package names the moved symbols.
4. `rows.go` drops to 895 lines: its entry is removed from the ratchet in `cmd/lym/filelength_test.go`, as `pattern/PATTERN-file-length.md` asks. Covered.
5. PATTERN rules:
   - `PATTERN-shell-guard-table`: the row stays in `shellguard`'s table and every engine renders it. Holds.
   - No PATTERN changes are declared, so none were checked.
   - `PATTERN-language-table` and `PATTERN-code-conventions`: the interpreter list is a fixed refusal that applies in every hub, not a choice made by the hub's language. No violation.
6. Commit message: the `Root-Cause:` trailer names the pattern gap the diff closes. No `Pattern-Departure:` or `Loosened-Check:` trailer is needed, since the diff removes no assertion. Covered.

**Findings**

- **F1.** Severity LOW, class consistency, location `docs/overview.md:782`.
  - Summary: the overview says the fourth `PreToolUse(Bash)` guardrail denies only "`sed -i`, `perl -i`, and a redirect, heredoc or `tee` into a source file". The diff makes the same row also refuse an inline or heredoc python, perl, ruby, node or php script that writes files, and the doc does not say so.
  - Evidence: `docs/overview.md:782` against `internal/shellguard/rows.go:103` and `:340`.
  - Fix: add the interpreter-script route to that sentence.
- **F2.** Severity LOW, class consistency, location `contracts/stencils/engine/claude/edit-directive.md:14` and `contracts/stencils/engine/codex/edit-directive.md:14`.
  - Summary: every spawned role's edit directive lists what the shell guard refuses and leaves out the new interpreter route. The goal asks that a subagent's brief or settings carry the no-shell-edit rule, so this list is the brief's statement of what the guard refuses, and it now understates the guard.
  - Evidence: the stencil line 14 against the steer at `rows.go:103`.
  - Fix: name "a python, perl, ruby, node or php script given inline or by heredoc that writes files" in both stencils.

**Tool calls**
- grep across `internal/shuttleengine`, `cmd`, `orchcli`, `shuttleparity`, `contracts` and `docs` for shell-edit tests, docs and stencils: the context had no search of the engine tests or the docs.
- grep `docs/overview.md` and the spec and stencil tests for `rows.go` and shell guard mentions: to find docs and keys that name the row or the file the code moved out of.
- grep the engine-term keys for moved publish symbols, and read the guardrail paragraph at `docs/overview.md:778-786`: to confirm the stale sentence.

I created no throwaway repositories.
