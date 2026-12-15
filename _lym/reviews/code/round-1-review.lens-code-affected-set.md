```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering what the diff forces outside the lines it touches.

**List: per change, the set found**

1. **`formatter.tool` removed, `formatter.runs` signature changed, `toolRun.program` and `toolSkip` added**
   - Registry `formatters` and `runTool`: covered.
   - `registry_test.go`: covered. It checks entries only, not fields.
   - `rustfmt_test.go`: covered. It builds `toolRun` without `program`, and `rustfmtEditionRuns` still leaves it unset.
   - No reference to `ruffTool`, `rustfmtTool` or `code.tool` is left in Go or Markdown.
2. **`ruffPosixProgram` and `ruffWindowsProgram` moved to `ruff.go` as slash paths**
   - The only users are in `ruff.go`, which applies `FromSlash` before touching the disk: covered.
3. **Ruff is chosen per file, with a PATH fallback**
   - `internal/sourceformat/doc.go`, `docs/languages.md` (kinds table) and the `langtable.go` kind comment: updated.
   - `docs/languages.md` (the `formatter` bullet), `docs/overview.md`, `docs/rust-hub.md`, `internal/loomcli/doc.go` and `internal/gateslot/template.yaml`: they name no ruff location, so they stay true.
   - `docs/python-hub.md`: it describes no formatter, so nothing in it goes stale.
   - `docs/research/harness-gap-survey.md`: names the kind only, stays true.
4. **Skip note text, and several skip notes per language**
   - `format_test.go` (python and typescript full-skip notes): the text is unchanged, covered.
   - `step_integration_test.go` (the partial form): covered.
   - `loomshed/formatgate.go`: joins any number of notes and parses none, covered.
   - `loomshed/formatgate_test.go`: uses its own sample notes, unaffected.
   - Comments in `loomcli/formatstep.go`, `loomshed/formatgate.go`, `shedrecipe/recipe.go` and `step.go` say "per language or file": loose, but already so at the base, where rustfmt could give one note per edition.
   - `Format` and `Outcome.Notes` comments in `format.go`: **not covered**, see finding 1.
5. **Rule documents**
   - PATTERN-language-table: `formatters` is still the one registry. No `languages.yaml` fact is spelled as a scanned literal, because `pyproject.toml` is not in the python row's `build_config`. So `ruff.go` needs no entry in the literal scan's exemptions.
   - `cmd/lym/verifiedtree_test.go`: allowlists `format.go` for `verifyrun.Run`, and the call is still there. Covered.
   - PATTERN-child-processes: the spawn is still logged in `runProgram`. Covered.
   - PATTERN-code-conventions: `venvName` repeats the value of `pythonimpact.VenvDirName`. I don't count this as a finding. The name is uv's fixed convention, the base already spelled it in this package, and sharing it would make the formatter import a scope-kind package.
   - No PATTERN change is declared, so none has to land.
6. **Stencils, specs and fixtures**
   - My search of the repository's Markdown, YAML, `.tmpl` and `.txt` files found no stencil or spec that states the changed behaviour or note.
7. **Commit trailers**
   - `Root-Cause:` names the removed defect correctly. There is no `Pattern-Departure:` trailer and none is needed.

**Findings**

1. **LOW, `consistency`, `internal/sourceformat/format.go:123`**
   - **Summary:** `Format`'s doc comment still says "A language whose program is missing or fails gets a note". A program can now be missing for only some files of a language, with one note per reason. `Outcome.Notes` at line 105 has the same gap: "one line per language or file whose formatting was skipped or failed".
   - **Evidence:** `format.go:212-218` adds one note per skip, and `ruff.go:34-41` makes one skip per distinct reason. The same diff corrected the matching sentence in `doc.go` ("A missing program skips the files it would format") but not these two.
   - **Fix:** reword both comments to say that each group of files left unformatted for one reason, and each failed program run, gets a note.

**Tool calls (2)**
- Searched for the removed symbols, the note wording and ruff mentions in research docs, and read the `formatter` bullet of `docs/languages.md`. My context held only the changed table row and partial search results.
- Searched Markdown, YAML and template files for formatter mentions, and read the format sections of `internal/loomcli/doc.go` and `docs/rust-hub.md`. My context held only single matching lines from them.

I created no throwaway repository.
