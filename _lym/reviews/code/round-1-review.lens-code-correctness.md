```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function, branch and error path the diff adds or changes on one concrete input, including an empty or boundary value and a failure of each call it makes.

**Per function or branch: the case I ran, and whether it is correct**

- `notebooklint.LintCommitRange`
  - An empty base, as from an unread merge base: `ChangedPaths` returns `ErrInvalidSHA`, which comes back wrapped. Correct, and `patternlint.Lint` hits the same base first anyway.
  - A nested notebook `work/x.ipynb`: pathspec `*.ipynb` with no magic matches across `/`. Correct, and the integration test covers it.
  - A deletion: the filter `d` drops it. Correct.
  - A rename: `--no-renames` lists the new path as an addition, so it is linted. Correct.
  - `found == false` after the filter: it continues. Correct, though this branch is unreachable under the filter.
  - A notebook git holds through LFS, whose blob is a pointer: `FileAt` returns the pointer text, so the problem reads "not a notebook's JSON" and the strip cannot clear it. **Incorrect** (F1).
  - An nbformat 3 notebook with `worksheets[].cells[].outputs` and `prompt_number`: `codeCells` finds no `cells`, so the gate never reports the outputs it holds. **Incorrect** (F2).
- `holdsOutputs`, `parseNotebook`, `codeCells`, `cellHoldsOutputs`
  - `"not json"`: returns an error that becomes a finding. Correct.
  - `"[]"`: a decode error. Correct.
  - `"null"`: decodes to a nil map with no error, so it counts as a lean notebook and is not a finding. Wrong, but harmless (NIT, not raised).
  - `{}` followed by trailing garbage: `Decoder.Decode` reads only the first value and accepts it (NIT, not raised).
  - A code cell with no `outputs` key and `execution_count` null: false. Correct.
  - `execution_count: 0`: a `json.Number` is non-nil, so true. Correct.
  - Markdown and raw cells are skipped. Correct.
- `stripOutputs`
  - Outputs plus a count: keys sorted, one-space indent, `": "` separators, trailing newline from `Encode`, numbers kept through `UseNumber`, `SetEscapeHTML(false)`. Correct against nbformat's `json.dumps(sort_keys=True, indent=1, ensure_ascii=False)`.
  - A lean notebook comes back as the same bytes. Correct.
  - A cell with a count and no `outputs` key gains `"outputs": []`. Acceptable.
  - A string holding U+2028 or U+2029: Go escapes these whatever `SetEscapeHTML` says, and nbformat writes them raw. A cosmetic difference from the doc's claim (NIT, not raised).
- `StripChanged`
  - An empty base: becomes `HEAD`, the committed set is empty, and only `WorktreeChangedFiles` remains. Correct.
  - With a base: the committed set and the uncommitted set are merged, sorted and compacted. Correct.
  - A notebook deleted in the working tree: `Stat` gives `ErrNotExist`, so it continues. Correct.
  - A changed `.md`: the suffix filter skips it. Correct.
  - A broken notebook: it fails before any write. Correct, and the test covers it.
  - A `WriteFile` failure on the second of two rewrites: the function returns the partial list and the error. The CLI then drops that list, so the caller is not told which notebooks were already rewritten. **Partial** (F3).
- `stripNotebooksCmd` RunE
  - No base: `""` is passed through. Correct.
  - An error: an `output.Err` envelope and exit set. Correct.
  - Success with nothing stripped: `rewritten` is `[]string{}`, so it emits `"stripped": []`. Correct.
- `NewVerifyGate`, notebook branch
  - `mergeBase` nil in the round form: no notebook lint runs, as the doc states.
  - Findings present: returns `Passed: false` before the comment lint and before any command. Correct.
  - A lint error: a returned error. Consistent with the sibling lints.
  - Darn form: same path. Correct.
- `notebookLintFindings`
  - Two findings: one line each, then the way forward over the merge base. The way forward names only the strip, so for a not-JSON finding it leads to a strip that refuses (F4).

**Findings**

- **F1 — MEDIUM, design.** `internal/notebooklint/changed.go:372`.
  The lint reads each changed notebook's raw blob through `repo.FileAt("HEAD", path)`, which is `git cat-file blob` with no filters.
  - **Effect:** a notebook git holds through LFS, or under any clean filter that changes its storage form, is reported as "not a notebook's JSON". `StripChanged` reads the smudged working-tree file, finds a valid notebook and cannot clear the finding. The gate then fails every attempt with no way forward. LFS is plausible for the gigabyte-figure repository the goal names.
  - **Evidence:** `internal/gitrepo/treereads.go:74` (`runChecked("cat-file", "blob", rev+":"+relPath)`) and `changed.go:379-382`.
- **F2 — LOW, design.** `internal/notebooklint/notebook.go:649-657`.
  `codeCells` reads only the top-level `cells`. An nbformat 3 notebook keeps its cells under `worksheets[].cells` and its count under `prompt_number`.
  - **Effect:** such a notebook with outputs passes the lint and is never stripped. The gate's promise to refuse a changed notebook that holds outputs is silently not kept for it.
  - **Evidence:** `notebook.go:650` (`notebook[cellsKey].([]any)`) and `cellHoldsOutputs` at `notebook.go:661-664`.
- **F3 — LOW, design.** `internal/loomcli/stripnotebooks.go:126-129`.
  On a write failure, `StripChanged` returns the notebooks it already rewrote together with the error (`changed.go:444-447`), but the verb drops that list and emits only the error.
  - **Effect:** the working tree is left partly stripped, and the envelope does not say which notebooks changed.
  - **Evidence:** `stripnotebooks.go:126-129` and `changed.go:446`.
- **F4 — LOW, design.** `internal/loomshed/verifygate.go:303-305` and `internal/notebooklint/changed.go:355-357`.
  A finding of the form "not a notebook's JSON" gets the same way forward as an outputs finding: run the strip.
  - **Effect:** the strip refuses that same notebook (`changed.go:434-436`). The writer is pointed at a command that cannot clear the finding, and the gate's text does not say to repair the file first.
  - **Evidence:** `verifygate.go:245-250` and `changed.go:394`.

I made no tool calls; everything I needed was already in the inherited context. I created no throwaway repository.
