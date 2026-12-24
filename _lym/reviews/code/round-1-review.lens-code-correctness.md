```yaml
lens: code-correctness
outcome: reported
```

Task: judge the correctness of the code the diff changes (lens code-correctness), by running each changed function and branch on concrete inputs.

**List**

`check.go`
- `Check`
  - Worker found, with `PromptFile` set: `duty.files` opens with the prompt file. Correct.
  - Worker absent: the zero `worker.Started` leaves the reviewer branch as it was before the diff. Correct.
  - Source-file error: an empty `Verdict` and the error are returned. Correct.
- `withPromptFile`
  - Empty prompt file (older plan): returns a clone. Correct.
  - Prompt file set: returns a new slice, so appending `review.Diff` does not alias `block.Files`. Correct.
- `checkTranscript` with an absolute prompt path: the joined form misses, and the second lookup on the plain path matches. Correct.
- `checkSourceFiles`
  - Doc block, or no file passing: returns nil and `Format` is not called. Correct.
  - File not at HEAD, deleted, or with changed code: reason added, not passed to the formatter. Correct, apart from finding 2.
  - `seed :=func(`: the tokens are the same, so gofmt repairs it. Correct.
  - Formatting changes tokens (Go import sort): the text is restored, and the file mode survives because the file exists. Correct for Go.
  - Formatting drops a trailing comma once a comment is gone (Rust): **wrong, finding 1**.
  - Formatter writes files outside the list (`rustfmt`): **wrong, finding 2**.
  - File under `testdata`, or no formatter declared: **no note, finding 3**.
  - Formatter program exits non-zero: the note names no file, **finding 3**. A half-written file is restored when its tokens differ. Correct.
  - Read or write failure in the second loop: **finding 4**.
  - Second check of a formatted file: gives the same result. Correct.
- `pathOf` with a nested slash path: correct.

`divide.go`
- `renderPrompts`
  - Ordinary block: distinct `.md`, `-review.md` and `.diff` names. Correct.
  - Large file or doc block: no review. Correct.
  - Stencil error: returned. Correct.
- `shortPrompt`: the opening line comes first, so the `HasPrefix` lookup in `lastStarted` still matches. Correct.
- `WritePlan`
  - `fullPrompt` survives `slices.Chunk` and the range copy. Correct.
  - Prompt write fails: the old plan stays, and its own time-stamped prompt files are untouched. Correct.
  - Plan read back with an empty `fullPrompt`: would write empty files, but the only caller passes a fresh plan and the doc comment requires one. Correct.

`cli.go`
- `formatterOf`
  - Config absent: formats. Correct.
  - `format: false`: does nothing. Correct.
  - Config unreadable: error before anything is written. Correct.
- `check`
  - Failing block: notes are returned beside the reasons. Correct.
  - `StorePeak` fails: the notes are dropped, but the next check gives them again. Acceptable.
- `checkCommand`: empty notes leave the key out. Correct.

**Findings**

1. **MEDIUM, design, `internal/rewriteengine/check.go:126`** (the `CommentsOnly(file, texts[file], formatted)` restore; line 105 of its diff piece)
   - **Summary:** outside Go, the restore branch undoes the formatting that a removed comment calls for, so the broken layout stays.
   - **Case I ran:** a Rust `Point {⏎ x: 1, // why⏎ y: 2,⏎ }` is stable under `rustfmt`. With the comment removed, `rustfmt` gives `Point { x: 1, y: 2 }` and drops the trailing comma. `call(first, second)` behaves the same way.
   - **Why it fails:** the grammar walk writes every anonymous `,` node into `code`, so `CommentsOnly` is false. The whole file goes back, including any other layout repair in it.
   - **No way out by hand:** if the checker formats the file by hand, the next check reports "more than comments and docstrings changed".
   - **Answer key:** it says "a layout change that the language's formatter makes is right" after a removed comment, and the same for the other languages. The change description admits the case, but the key does not exempt it.
   - **Evidence:** `grammar.go` `visit`; `check.go` `checkSourceFiles`; the `rustfmt` run below.

2. **MEDIUM, design, `internal/rewriteengine/check.go`, the `sources.Format(rewritten)` call, with `internal/rewritecli/cli.go:429`**
   - **Summary:** files the formatter writes outside the passed list are neither restored nor noted.
   - **Mechanism:** `rustfmt` follows the modules of a file it is given (`internal/sourceformat/doc.go`, "A module rustfmt follows from a file it was given is one such file"). The two other callers of `Format` run `PutBackUnasked` for this; `formatterOf` keeps only `.Notes`.
   - **Case:** a block holds `src/lib.rs` with `mod other;`, and `other.rs` belongs to another block or area.
   - **Results:**
     - `other.rs` can be rewritten while its worker edits it.
     - If the rewrite changes its tokens, its own check fails for code its worker never touched.
     - If no area holds it, it stays dirty, and the spec says `lym fabric merge-in` refuses a worktree with tracked uncommitted changes.
     - A module in the same block whose code changed is formatted too, against the doc comment of `Check`.
   - **Fix caution:** putting files back to HEAD, as `PutBackUnasked` does, would destroy other workers' uncommitted text. The fix needs the bytes from before the run.
   - **Evidence:** `sourceformat/doc.go`; `sourceformat/step.go` `PutBackUnasked`; `gatecli/fixerformat.go`. I did not run the module case.

3. **LOW, design, `internal/rewritecli/cli.go`, `checkCommand` help ("notes names what was left unformatted")**
   - **Summary:** `notes` omits some unformatted files and does not name others.
   - **Silent cases:** a file under `testdata` is skipped with no note (`sourceformat/format.go` `Format`, the `UnderTestdata` `continue`). So is a TypeScript file whose manifest is absent or declares no formatter (`nodepackage.go` `nodePackageTool`).
   - **Unnamed cases:** a missing or failed program gives `rust: … exited 1` or `N of M python files were not formatted`, with no path. The spec's checker is told to settle "each file in the `notes`", which it cannot do from such a note.

4. **LOW, design, `internal/rewriteengine/check.go`, the second loop of `checkSourceFiles`**
   - **Summary:** an early return on a read or write error leaves later files unrestored.
   - **Case:** the formatter changed code in files 1 and 2, and reading or restoring file 1 fails. The function returns at once, so file 2 keeps the code change and the note naming it is lost. A later check then blames the block for it.
   - **Likelihood:** rare, since it needs an I/O failure.

**Tool calls**
- `rustfmt` and `gofmt` over text on stdin, writing no file: my context held no evidence of how a formatter treats a trailing comma after a comment is removed.
- Search of `gitrepo.FileAt`, the `ToolFileRead` producers and `verifyrun.Run`: these are callees of the changed code that the manifest lacks. No finding came from them.

I created no throwaway repository.
