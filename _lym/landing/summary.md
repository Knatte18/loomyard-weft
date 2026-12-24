# Format rewritten files, shorten agent prompts, add a rewrite checker

A rewrite could commit broken layout, since `lym rewrite check` compares code tokens and so passes a change of layout alone.
Its leads were also costly, since they wrote out each agent's whole prompt and read it back,
and the coordinator filled its context by checking and correcting the areas itself.

## What changes

- `lym rewrite check` formats each source file of the block in which only comments and docstrings changed,
  with the language's formatter, whether the block passes or not.
  `gate.format: false` turns this off too.
  Its new `notes` field names files and languages left unformatted,
  except a language the repository declares no formatter for.
- `divide` writes each agent's full prompt to a file under `.lym/rewrite`,
  and the plan's `prompt` is a short one that names it in `prompt_file`.
  `check` fails a block whose worker or reviewer did not read that file.
- The coordinator only organises.
  `contracts/specs/rewrite-coordinator-spec.md` gives each finished area, pilot areas included,
  to a fresh checker subagent that samples it, corrects it and answers in a few lines, with the details in a file.
- The `rustfmt` formatter kind runs once per file, on the file's text, from the file's directory.
  This applies to every caller of the formatter, so the modules a given file declares are no longer rewritten.

## Design decisions

- A formatting that would change the code, as `check` reads it, is undone and noted.
  The checker then formats such a file by hand and keeps the result unless it changes the code's meaning.
- A trailing comma that a formatter adds or drops counts as layout in Rust and TypeScript.
  It stays code where it carries meaning: Rust macro token trees and one-element tuples,
  TypeScript `<T,>` and array elisions.
  Python is unchanged.
- The checker puts back code changes that no formatter would make,
  and does not answer `commit` while `check` reports changed code, unless the formatter's own result is the cause.
  Only the spec text enforces this.

## To check by hand

- That `## A checker` in the coordinator spec, steps 4 and 8, leaves no way to commit an area with changed code.
- That the `<area>-<n>` file names in section 3 of the spec keep a pilot's reports and details files from its round's.
- That `isLayoutComma` in `internal/rewriteengine/grammar.go` lets a formatted file stand
  when the formatter drops a trailing comma after a removed comment.
  It was not verified that Prettier drops trailing commas in TypeScript as `rustfmt` does in Rust.
- That `formatFileThroughStdin` in `internal/sourceformat/rustfmt.go` leaves child modules alone.
  Its test case in `format_test.go` is skipped on a machine without `rustfmt`.

## Merge danger

**Door:** two-way
**Blast radius:** sourceformat
