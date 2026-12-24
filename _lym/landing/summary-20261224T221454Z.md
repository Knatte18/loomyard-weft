# Format rewritten files in `lym rewrite check` and shorten prompts

A rewrite of comments could commit files with broken layout, because `lym rewrite check` compares code tokens and those hold no layout.
Its leads also copied every worker's and reviewer's whole prompt out, and its coordinator filled its own context with reports and source.

- `lym rewrite check` now formats each source file of the block in which only comments and docstrings changed,
  with the formatter of the file's language, whether the block passes or not.
  Its output lists in `notes` what was left unformatted and why.
- `lym rewrite divide` writes the full prompt of each worker and reviewer to a file beside the plan, `prompt_file`.
  The plan's `prompt` is now a few lines: the opening line by which `check` finds the agent, and the path of that file.
  `check` fails a block whose agent never read its full prompt.
- `rewrite-coordinator-spec` has the coordinator only start leads and checkers and commit.
  A fresh checker takes each finished area, corrects it, writes the details to a file and answers in at most five lines.
  The coordinator reads source only for a point a checker could not settle.

## Design decisions

- Broken layout is repaired and fails no block, so no agent has a step to remember for it.
- A formatter's result is kept only when the file's code tokens stay the same.
  Otherwise the file is put back and named in `notes`, since a later check would report the formatter's change as a change of code.
  A formatter that drops a trailing comma once a comment is gone is such a case, and the checker of the area settles it.
- `gate.format: false` turns this formatting off too. A file under `testdata` is never formatted.
- A plan stored before this change names no prompt file, and its blocks are checked without that condition,
  so a rewrite in progress can go on.
- `rustfmt` also formats the modules a file declares, so on a Rust repository a check can change the layout of files outside its block.

No rewrite has been run by the new coordinator text.

## Merge danger

**Door:** two-way
**Blast radius:** rewrite
