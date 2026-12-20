```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens fork. I ran each changed function by hand on concrete inputs.

**Per function and branch: the case I ran, and whether it is correct**

- `moveLines`, same-file branch, `sub/a.go:3-4` → `sub/a.go`: correct. The test row `SpanWithinFile` agrees.
- `moveLines`, same-file detection, `sub/a.go` against `./sub/a.go` or `sub//a.go`: correct, `filepath.Clean` unifies them.
- `moveLines`, same-file detection, a symlink `sub/l.go` → `sub/a.go`, or `Sub/A.go` on a case-insensitive filesystem: wrong. It takes the `Between` branch. The destination write puts the block into the shared file, then the source write overwrites it with the cut text, so the block is in neither file (finding F1).
- `moveLines`, destination missing with `at == Append` and the span outside the source, e.g. `sub/a.go:9-12 new/dir/x.go`: wrong. `MkdirAll` creates `new/dir` before `Between` refuses, so a refused move changes the tree (F4).
- `moveLines`, destination missing with `at != Append`: correct. The `ReadFile` not-exist error is returned and nothing is written.
- `moveLines`, destination `""`, `"sub"` or `"sub/"`: correct. `ReadFile` errors with something other than not-exist, so the move is refused.
- `moveLines`, destination `../escape.go`: correct. `os.Root` refuses the escape. The test row agrees.
- `moveLines`, destination write fails partway (disk full): wrong. `Root.WriteFile` truncates first, so the destination's original content is lost. The source still holds the block, but the old destination bytes are gone, against the comment's promise of "never in neither" (F3).
- `moveLines`, source write fails after the destination write: correct. The error names both files.
- `moveLines`, an existing file with mode 0755: correct. `WriteFile` keeps the mode of an existing file.
- `moveSourceOf`, `sub#Foo`: correct.
- `moveSourceOf`, `sub#Missing` (not_found), ambiguous or multipart: correct, refused with the status.
- `moveSourceOf`, malformed `a.go:3-`: correct, rejected by quarry with the "neither path:start-end nor a glyph" message.
- `moveSourceOf`, self glyph `internal/linemove#` or `sub/a.go#`: wrong. Status is `found` with `Listing` set and `Symbols` empty, so `result.Symbols[0]` panics with index out of range. No recover exists in `clihelp` or `cmd/lym`, so the answer is a Go stack trace, not a JSON envelope (F2).
- `moveSourceOf`, grouped const member `internal/shellguard#SwitchNone`: wrong in effect. The span is 20-21, inside `const (`, so the block moved out is the bare `SwitchNone Switch = ""` with no `const` keyword and does not compile.
- `moveSourceOf`, `internal/testkit/scankit#startDirErr`: wrong in effect. The span 142-148 also carries `startDir`, so one glyph moves two declarations (F5).
- `parseFileSpan`, `a.go:3-4`: correct.
- `parseFileSpan`, `a.go:0-2` and `a.go:2-1`: correct, refused by `checkSpan`.
- `parseFileSpan`, `a.go:3-4-5`: correct. It falls through to the glyph path and is rejected.
- `moveDestinationOf`, `c.go:3`: correct.
- `moveDestinationOf`, `c.go:-1`: correct, refused by `insertionIndex`.
- `moveDestinationOf`, `c.go:0`: wrong. It equals `Append`, so the block is silently appended instead of the input being refused (F6).
- `moveDestinationOf`, `c.go:`, `c.go:x` or `c.go:3-5`: wrong. `Atoi` fails, the whole string becomes the path, and a file named `c.go:3-5` is created and appended to (F6).
- `insertionIndex`, `at` equal to `count+1`, and `at = 1` on an empty destination: correct.
- `checkSpan`, `End &gt; count` and `Start &lt; 1`: correct.
- `splitLines`, empty input, no final break, and CRLF: correct.
- `blockOf`, last line without a break in a CRLF file: it gains `"\n"` rather than `"\r\n"`, giving mixed line endings (F8).
- `cut`, span at the start followed by a blank line: correct.
- `cut`, span at the end preceded by a blank line: correct.
- `cut`, a middle span with blank lines on both sides: correct.
- `cut`, `"a\n\n\nf\n\nb"` with span 4-4: wrong against the doc. It leaves two blank lines, though `doc.go` says the gap closes to at most one (F7).
- `cut`, `"a\nf\n\n"` with span 2-2: wrong against the doc. It leaves a blank last line (F7).
- `insert`, index 0 into an empty destination: correct.
- `insert`, previous line lacking a break: correct, it gains one.
- `insert`, a block that opens with a blank line (a path span): it adds a second blank line next to it (F7).
- `Within`, `at` inside the span: correct, refused.
- `Within`, `at == span.Start` and `at == span.End + 1`: correct, the text comes out unchanged.
- `Within`, `at` on the blank line that `cut` drops: correct. The shift is computed right: in `a,"",f,"",b` with span 3 and `at = 4`, the result is the same text.
- `Within`, `MoveDown`, `MoveUp` and `MoveBetweenLaterLines`: correct.
- `Between`, every table row: correct.
- `moveAnswer`: correct. `at` is left out for an append, so `c.go:0` reads as an append.

**Findings**

- **F1.** MEDIUM, design, `internal/quarrycli/move.go:611`.
  Same-file detection compares cleaned path strings, so two spellings of one file (a symlink, a hard link, or different case on a case-insensitive filesystem) take the cross-file branch. The source write then overwrites the destination write, and the block ends up in neither file.
  Evidence: `move.go:611` and `move.go:637-640`.
- **F2.** MEDIUM, design, `internal/quarrycli/move.go:679`.
  A self glyph such as `pkg#` or `pkg/file.go#` resolves `found` with a listing and no symbols. `result.Symbols[0]` then panics, and the verb prints a stack trace instead of refusing with a JSON envelope.
  Evidence: `move.go:676-679`, `answer.go:264-277`, and the live `lym quarry resolve internal/linemove#`, which answered `status: found` with only `listing`.
- **F3.** LOW, design, `internal/quarrycli/move.go:637`.
  `Root.WriteFile` truncates before it writes, so a failed or partial destination write destroys the destination's original content. A temp-file-and-rename write would avoid this, and `internal/fsx` has one.
  Evidence: `move.go:636-639`.
- **F4.** LOW, design, `internal/quarrycli/move.go:625`.
  `MkdirAll` creates the missing destination's directories before `linemove.Between` can refuse the span, so a refused move leaves new directories behind, against "Both files are left unchanged when the move is refused".
  Evidence: `move.go:622-635`.
- **F5.** MEDIUM, design, `internal/quarrycli/move.go:679`.
  A glyph that names a member of a grouped `const`/`var`/`type` block, or one name of a multi-name spec, moves a fragment that does not compile on its own or moves several declarations. The help text says a glyph names "one declaration", and the verb neither refuses such a glyph nor warns about it.
  Evidence: the live answers for `internal/shellguard#SwitchNone` (span 20-21, which sits inside the `const (` group at `rows.go:19-23`) and for `internal/testkit/scankit#startDirErr` (`var startDir, startDirErr`).
- **F6.** LOW, design, `internal/quarrycli/move.go:707-717`.
  A malformed destination suffix (`c.go:`, `c.go:x`, `c.go:3-5`) is taken as part of the file name, so a stray file is created and appended to instead of the move being refused. `c.go:0` silently appends instead of being refused as line 0.
  Evidence: `move.go:712-716` and `linemove.go:161-163`.
- **F7.** LOW, design, `internal/linemove/linemove.go:217-223`.
  `cut` drops at most one neighbouring blank line, and `insert` does not look at the block's own edge lines. Several neighbouring blank lines therefore survive, contrary to `doc.go`'s "closes to at most one blank line", and a cut that is followed only by a trailing blank line leaves a blank last line.
  Evidence: `doc.go:75-76` and `linemove.go:217-223,247-260`.
- **F8.** NIT, design, `internal/linemove/linemove.go:194-198`.
  `withBreak` adds `"\n"` even in a CRLF text, so a CRLF block or destination whose last line has no break gets mixed line endings. That contradicts the summary's claim that a CRLF file stays CRLF.
  Evidence: `linemove.go:194-199,250-253`.

I made no tool calls and created no throwaway repository.
