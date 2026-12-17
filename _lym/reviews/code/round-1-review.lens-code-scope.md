```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's goal points in the decision record.

**Decisions.** The record has no `Added after Discussion` entries.
- **G1:** the shell guard refuses a write, create or move into `<root>/_lym` or `<root>/.lym` when the root is not the anchor, and names the anchor path as the way forward.
- **G2:** a commit on a task branch that adds a path under `<root>/_lym` or `<root>/.lym`, with the root not the anchor, is refused before it lands, as a second guard.
- **G3:** extend the existing shell-guard and commit-guard tests with a hub whose anchor is a subdirectory, with no new test file.

**Per change:**
- **C1 → G1.** The shell guard row: `internal/shellguard/straylymdirs.go` (`StrayLymDirs`, `strayLymDirsRow`, `strayLymDirsPattern`), the `Rows` signature and its final append in `rows.go`, the `shellguard/doc.go` paragraph, and `lymdirs` in the allowed imports.
- **C2 → G1, delivery.** `shuttleengine.Config.StrayLymDirs` and `withStrayLymDirs` in `config.go`, filled by `NewRunner` in `run.go`. The condensed `paneCwd` doc lines in `run.go` are forced by the file-length ratchet (commit 051413e).
- **C3 → G1, delivery.** Both engines carry the row through settings, the notice and the manifest:
  - Claude: `standingDeniesFor`, `shellGuardDenies`, `guardCandidates`, and the `claudeengine/doc.go` line.
  - Codex: `guardInputs.strayLymDirs`, `launchFacts.strayLymDirs`, `installedGuards` and `guardCandidates`.
- **C4 → forced by C1.** Every other `Rows` caller now passes the zero `StrayLymDirs{}`: `cmd/lym/norecoverydeny_test.go`, orchcli `denypython_integration_test.go`, shuttleparity `seats_test.go`, the claudeengine `init` and tests, and the codexengine tests.
- **C5 → forced by C2.** The `//lym:seam internal/shellguard#StrayLymDirs` markers in the battencli, loomcli and envkit wiring tests.
- **C6 → G2.** `internal/landingshed/straylymdirs.go` (`changeStop`, `strayLymStop`), both `autorunStop` call sites in `finalize.go` switched to `changeStop`, the `doc.go` paragraph and the import allowlist.
- **C7 → G3, shell-guard half.** The deny/allow rows and steer check with `sampleStray` in `rows_integration_test.go`, and `sampleStray` threaded through `TestCheckTexts`, `TestRows_EngineTexts` and `TestRows_SteersOpenWithWholeCommandRefusal`.
- **C8 → G3, commit-guard half (only partly).** `TestFinalize_LymDirsOutsideTheAnchor` is added to the existing `internal/landingshed/autorun_test.go` and its file header is updated.
- **Commit abdc65b → forced by C6.** It only rewraps the comment lines it touches.

**Per decision:**
- **G1:** built by C1, C2 and C3.
- **G2:** built by C6, but as a Finalize halt on the landing, not as a refusal of the commit (finding F1).
- **G3:** the shell-guard half is built by C7. The commit-guard half is built only by C8, which extends a Finalize test, not the existing commit-guard test (finding F1).

No change traces to nothing, and no `Pattern-Departure:` trailer appears in the range.

**Findings**

- **F1 — severity MEDIUM, class `decision`.**
  - Location: `internal/landingshed/straylymdirs.go:39` (`strayLymStop`) and `internal/landingshed/autorun_test.go:150` (`TestFinalize_LymDirsOutsideTheAnchor`).
  - Summary: G2 asks that the commit be refused and G3 asks to extend the existing commit-guard tests. The diff leaves the commit in place, halts the landing in Finalize instead, and extends `autorun_test.go` rather than the existing commit-guard test. Whether the landing halt is the guard the board entry means is a scope call for the parent.
  - Evidence:
    - An existing commit guard and its table test, which the diff does not touch: `internal/fabriccore/commitguard.go:21` (`CommitGuard`), `internal/fabriccore/commitguard_test.go:12` (`TestCommitGuard`), and its use in `internal/fabricengine/commit.go:101`.
    - The git shim runs pre-commit hooks for forwarded commits: `internal/gitshim/run.go:372`.
    - The writer's own reason for the landing-time choice is the "Design decisions" section of `_lym/landing/summary.md`. That is a claim, not a ruling, and the record has no `## Rulings` entry.
  - Fix: leave the code in place and defer to the run's parent. The parent either rules that the Finalize landing halt and its `autorun_test.go` table meet G2 and G3, or asks for a commit-time refusal with rows added to the existing commit-guard tests.

Tool calls: none. My inherited context already held the decision record, board body, diff, commit log, and the commit-guard and git-shim files the finding cites.

Throwaway repositories created: none.
