```yaml
lens: code-affected-set
outcome: reported
```

Task: `code-affected-set` lens, covering what the diff forces outside the lines it touches.

**List: per change, the set found**

1. **New verb `lym loom output-paths`**
   - Covered: the pre-run in `cli.go`, the audience annotation, the `AddCommand` list, the loomcli `doc.go`, and the verb list and prose in `docs/overview.md`.
   - Not covered: `lymReadOnlyAllowed` in `internal/shellguard/readonly.go`, with its comment and rows test (F1).
2. **New "Output files" section in both edit directives**, which reaches every role whose opening stencil renders the directive
   - Covered: the editdirective `doc.go`, `PATTERN-stencil-ownership.md`, the `govalues_test.go` rows, and every seat and spawned role whose files sit in its run record.
   - Not covered: the read-only answerer (F1), the resumed driver (F2) and webster's implementer forks (F3).
3. **`ResolveInside`**
   - Covered: `docs/overview.md`, `docs/shared-libs/lymcwd.md`, `PATTERN-cwd-resolution.md` and `TestResolveWithin`.
   - Not covered: the header of `lymcwd_test.go` (F4).
4. **`ReadRunOutputs` and `OutputPathsVerb`**
   - Covered: the shuttleengine `doc.go`, its one caller, and the `//lym:watch` patterns.
5. **Test file and test function renamed to `backendhub`**
   - Covered: no reference to the old file or function name is left anywhere in the tree.
6. **Darn writer stencil and orch note template**
   - Covered: no existing rule in either was dropped. The handoff, soft-handoff and defer-refused requests all point at the note template.
7. **PATTERN changes and commit trailers**
   - No changes were declared, so none is missing. The `Root-Cause:` trailer names the defect the diff fixes.

**Findings**

**F1: BLOCKING, design. `internal/shellguard/readonly.go:34` (`lymReadOnlyAllowed`)**
- **Summary:** The edit directive now orders the read-only answerer to run `lym loom output-paths`, but that session's shell guard refuses the verb.
- **Evidence:**
  - `lymReadOnlyAllowed` lists `"loom": {"peers"}` only, and the pattern refuses any other subcommand of a listed module.
  - `internal/autonomyengine/answerer.go:143` sets `ReadOnly: true`.
  - `contracts/stencils/autonomy/autonomy-answerer.md` renders `{{.edit_directive}}`, then writes `{{.verdict_path}}`.
- **Rule broken:** `PATTERN-refusal-way-forward` says "no refusal, stencil or spec names a step agents' settings deny". The directive's fallback ("When it refuses, read the path in your instructions again") softens the effect, but the first step named is still denied.
- **Fix:** Add `output-paths` to the `loom` list, since the verb is a read. Extend the comment above the map, which says what the listed verbs read. Add a `read-only-lym` row beside `loom_peers` at `internal/shellguard/rows_integration_test.go:502`.
- **To check for the fix:** the verb's pre-run calls `hubgeom.ReconcileBeforeLoad`, which can write hub config when the build stamp is stale. I did not check whether the already allowed `lym loom peers` takes the same path beyond `cli.go`, where the reconcile runs before the group skip for both.

**F2: MEDIUM, design. `contracts/stencils/shed/shed-template-driver.md:165`, with `contracts/stencils/engine/claude/edit-directive.md:29` and the codex copy**
- **Summary:** After a resume, the driver must write its stop report to a new path, but the verb still prints the first one, so the two instructions in its prompt conflict.
- **Evidence:**
  - The driver stencil's `## Resume` says to "write every later stop report of this attempt to that path", the path the resume line names.
  - `resumeReportPath` (`internal/loomcli/driverresume.go:34`) picks a fresh path and writes it only to the resume-report file, never to `run.json`.
  - `driverSpec` (`internal/loomcli/driverspec.go:58`) recorded the original report as the run's only output file.
  - The directive says to write to the path the verb prints and never to a remembered one. Its exception covers only files the verb does not list.
- **Effect:** A driver that follows the directive overwrites the earlier stop report. `lym loom resume` has already returned the new path as `stop_report` (`internal/loomcli/resume.go:202`), and nothing is written there.
- **Fix:** In the driver stencil's `## Resume` section, say that the resume line's path replaces the one `lym loom output-paths` prints for the stop report. The alternative is to make the verb return the resume-report path for a resumed driver.

**F3: LOW, consistency. `contracts/stencils/engine/claude/edit-directive.md:31` and the codex copy**
- **Summary:** The directive says an unlisted file's path is in the `prompt_path` file or an instruction file that prompt names. That is false for webster's implementer forks.
- **Evidence:**
  - A fork inherits Master's directive. Being in-session, it should also carry Master's strand name; I inferred that and did not run it.
  - The verb then lists Master's `outcome.yaml` and `summary.md` (`internal/websterengine/runlevel.go:737`), which `contracts/stencils/webster/webster-prefix-fork.md` tells the fork never to write.
  - The fork's own batch report is unlisted. Its path is in the fork prompt file, which the `begin-batch` envelope names and Master's prompt does not.
- **Fix:** Add one line to `webster-prefix-fork.md`: the batch report's path comes from this file, and `lym loom output-paths` lists Merriam's files, not the fork's.

**F4: NIT, consistency. `internal/lymcwd/lymcwd_test.go:4`**
- **Summary:** The file header lists what the file covers for `ResolveWithin` and omits `ResolveInside`, which `TestResolveWithin` now also asserts.
- **Fix:** Name `ResolveInside` in that header sentence.

**Tool calls (4)**
1. Searched for references to the renamed test and to `lym loom peers`, and read the read-only guard's test rows. My context held neither the old name's references nor those rows.
2. Searched for read-only launches and cwd docs, and read `resumeReportPath`. My context had only its call sites.
3. Read the denied-step rule in `PATTERN-refusal-way-forward.md` and the shellguard doc passage. My context had only the index line.
4. Searched for docs that describe the edit directive and for readers of the stop-report path. My context had no list of either.

I created no throwaway repository.
