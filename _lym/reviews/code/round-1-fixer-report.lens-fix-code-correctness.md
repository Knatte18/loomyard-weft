```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (fix-code-correctness lens).

1. **LOW**: `putBackUnasked` in `internal/sourceformat/step.go` overwrites any tracked file that became dirty during the formatting run, whoever changed it.
   - Case: the worktree is clean at `DirtyPaths`, then an operator or another process saves an edit to `README.md` while a formatter runs.
   - The second `DirtyPaths` lists that file, and it is written back to its content at HEAD. The edit is lost, and the note blames "a formatter".
   - Before the fix, such an edit was left alone. The window is the formatter's run time, up to the 5-minute timeout of each run.
   - The review's proposed fix assumes every such path is the formatter's.

2. **LOW**: `runProgram` in `internal/sourceformat/format.go` keeps the note "…, so no %s file was formatted" for a `QuoteArg` failure.
   - `runTool` now makes one run per edition.
   - If one run holds a file name that cannot be quoted, the other edition's run still formats and may be committed, so the note is false for that case.

3. **LOW**: `formatStepOf`'s comment in `internal/loomcli/formatstep.go` is now stale.
   - It says "The step answers one note per language or file it left unformatted."
   - `report.Notes` now also carries a note for each file a formatter changed without being asked, most of which were put back.

The rest held on the inputs I traced:
- `crateEdition` terminates and picks the expected manifest for `src/a/b.rs`, `build.rs` and an inherited edition.
- `UnstagePaths` with no files returns nil, so the `putBack` call on the new `DirtyPaths` error path is safe when nothing was rewritten.
- Both new tests failed with their code broken.
- I found no caller of the changed `runTool` signature that was left broken.

Tool calls:
- `grep` of `UnstagePaths` in `internal/gitrepo`: the context did not show how it handles an empty list.
- `cat` of `internal/loomcli/formatstep.go`: the context did not show the caller of `Step.Run`.

No throwaway repository was created.
