```yaml
lens: code-correctness
outcome: reported
```

**Lens code-correctness:** I traced each function and branch the diff adds or changes and found one LOW finding.

**Function or branch, the case I ran, correct or not**

- **`makeChangeList`, ungated** (`gateFixed=false`, `measureCall=""`, `subagentModel="sonnet"`)
  - The list opens with `darn-fragment-make-change`. Each of the three parts goes through `ReadForEngine`, the include gets resolved, the part's own comment is stripped and its newlines are trimmed. The parts are then joined with `"\n"`.
  - `FillWith` strips the leading comment again, which does nothing here, because each part's comment is already gone. Without that per-part strip, the comments of the two later parts would have leaked into the prompt, so the strip is needed.
  - The measurements part keeps its three-space indent, so it continues item 3. The docs part opens at `4.`.
  - Passing `measure_call` blank to a text that has no such marker behaves as it did before.
  - **Correct.**
- **`makeChangeList`, gated, no test tier** (`gateFixed=true`, `measureCall=""`)
  - The head's `{{- if .measure_call}}…{{- else}}…{{- end}}` stays inside one part, so joining the parts does not split the block.
  - The `{{- end}}` trims back to the `else` text, and "Commit a step as soon as…" follows.
  - **Correct.**
- **`makeChangeList`, a read of `darn-fragment-measurements` fails** (file missing): the loop returns the error from `ReadForEngine` unwrapped, which matches the earlier single-read path. **Correct.**
- **`makeChangeList`, the fill fails in a later part** (for example, a marker in `darn-fragment-docs-and-commits` that no value covers, under `missingkey=error`): the error says `fill stencil darn-fragment-make-change: …` and names the head, not the part that failed. **Misreported**, see finding F1.
- **`Rows`, raw go steer, any `foreground`:** the sentence ending "between calls." runs into `gateRuleAnswers`, which opens with a space, then into " Run every other check…".
  - The text holds none of `forbiddenSteerChars` (`'"\`) and no line break, so the notice, which is the steer plus ".", is still one line.
  - The settings golden shows the same insertion 32 times.
  - **Correct.**
- **`refuseRawRow`, `refuseRaw=["dotnet test"]`:** the steer now ends with "that line names." when it used to end with no period. `SteerFor` and the Claude and Codex deny paths (`claudeengine/settings.go:460`, `codexengine/guards.go:119`) send the steer as it is, so no double period comes out. The notice is unchanged. **Correct.**
- **`refuseRawRow`, empty `refuseRaw`:** this row is not built, because of the `len(refuseRaw) &gt; 0` guard in `Rows`. **Correct.**
- **`isEditDirectiveCopy`, inputs `engine/claude/edit-directive` and `burler-step-fix`:** the first is true because the directory name matches the engine block name, and the second is false. This is the same predicate the old inline closure used. **Correct.**
- **The `waiting for another session's answer` owns-function, inputs `engine/codex/await-ready`, `engine/claude/fork-wait` and `engine/codex/fork-wait`:**
  - `engine/codex/await-ready` is true.
  - `engine/claude/fork-wait` is true.
  - `engine/codex/fork-wait` is false. The phrase scan already leaves Codex engine blocks out, so a Codex fork-wait copy holding the phrase is not scanned either.
  - **Correct.**
- **Include depth, gate fixer body → `gatefix-fragment-fix-rules` → `loom-fragment-worktree-root` → engine blocks:**
  - With `fragmentLevels=2`, the body reads with levels 2. Fix-rules reads with 1, and its includes of worktree-root and what-to-leave read with 0.
  - Worktree-root includes only engine blocks, which pass at levels 0 (`engineblock.go:119`).
  - **Correct.**
- **Marker fill for included fragments** (`rename_tools`, `worktree_root`, `lens_report_path`, `files_dir`): includes are resolved before the fill runs, so the includer's values fill them. Webster passes `rename_tools` (`websterengine/render.go:166`, `:274`), and Weaver's template still declares the marker through its include. **Correct.**

**Findings**

- **F1**
  - Severity: LOW
  - Class: design
  - Location: `internal/darnengine/spec.go`, `makeChangeList`, at the `fmt.Errorf("fill stencil %s: %w", head, err)` line.
  - Summary: the joined text is filled as one template, so a parse or missing-marker error in `darn-fragment-measurements` or `darn-fragment-docs-and-commits` is reported as an error in the head stencil. That points an operator at the wrong file.
  - Fix: name all three joined parts in the message, for example `fill stencils %s, %s and %s`. The other way is to parse each part on its own before joining them.
  - Evidence: `internal/darnengine/spec.go` diff hunk at lines 244–258, and `internal/stencil/stencil.go:36-39`, where one parse covers the whole template under `missingkey=error`.

No throwaway repositories were created.

**Tool calls**

1. Read `stencil.Fill`, `FillWith` and `StripLeadingComment` in `internal/stencil/stencil.go`, to see how a fill strips comments and reports errors on the joined text; the manifest lacked them.
2. Grepped the settings golden for the rendered "that line names" ending and searched for steer-period handling, to check how the new sentence ends.
3. Read `refuseRawRow` and the steer consumers, to check that the refuse-raw steer, which now ends in a period, gets no second period.
4. Read `SteerFor` and the engine deny paths, to confirm that a steer is sent as it is.
