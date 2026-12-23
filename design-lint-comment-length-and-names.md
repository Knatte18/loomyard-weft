# Flag comment blocks that are too long or name another package

`lint-comment-length-and-names` · Task · enhancement, lint · draft

Depends on: `scr:skill-text-fixes`

## What was seen

From GitHub issue #536: agents write many comments that say how another package, tool or caller behaves.
They go stale when that part changes, and a later agent trusts them.
Scribe's `code-quality` skill forbids them, but `lym loom lint-comments` checks only wrapped breaks and line length.

Measured on `528af50ab`, Go files without tests: 559 comment blocks longer than 15 lines, 379 of them outside `doc.go`.

## Wanted

Two new findings in `internal/commentlint`, for Go rows only, that block as the lint's other findings do.
They were designed as D18 and D19 of the Sketch `repo-rewrite` and taken out of it on 2026-12-23.

### A comment block that is too long

- A new or grown comment block is a finding above 15 lines, and above 40 in `doc.go`.
  Grown means longer than the block at the same declaration in the base text.
- A block that shrinks, or whose text stands unchanged in the base text of any file the diff changes or deletes, is never a finding.
- Directives and generated files are exempt, and the limits are constants beside the line-length limit.
- The finding names the way forward: cut the block, or move how the parts work into a design doc.

### A comment that names another package or tool

A new or changed comment line is a finding when it holds one of these, outside the file's own package:

- an import path or directory path of a package of the repository;
- `<package>.<Exported name>` where the package is one of the repository's;
- a program the repository builds, followed by one of its verbs, in backticks.

These are no findings:

- a package name alone, since many are ordinary words such as `state` and `lock`;
- a package's own name and paths;
- a `<package>.<Exported name>` that stands in the declaration the comment documents, such as a parameter's type;
- a program's verb in the package that builds the program, or in one with a string literal that opens with one of the verb's words.

The way forward it names: say what the code itself does, or drop the name.

## Held against scribe's rules

The operator said on 2026-12-23 that scribe's rewrite of its skills is not finished, and that they say when it is.
This task stays a draft until then: release it only on the operator's word that scribe is finished.
Hold both findings against the finished `code-quality` and `golang-code` skills before this is built:
where a rule there allows a comment a finding would flag, the limit or the exemption follows scribe.

Against the unfinished text on scribe main at `ba6236f`:

- The skill asks for a second look at a docstring above 10 lines, so a stop at 15 agrees with it.
- It allows a docstring to name only the symbol itself, its signature, a type's members and a standard-library or language contract,
  and says never to write how a function can fail.
  The Sketch's exemption for names that start with `Err` rested on an older rule and is dropped here.

## Done when

- Rows in the existing table tests of `internal/commentlint` cover a new, a grown, a shrunk, an unchanged and a moved long block, the `doc.go` limit, each named form and each exemption.
- The change description states how many findings each rule gives over loomyard's tree when every line is taken as new,
  from `lym loom lint-comments --base 4b825dc642cb6eb9a060e54bf8d69288fbee4904`, git's empty tree.
- `docs/code-comment-conventions.md` names the two checks in its enforcement section and what they do not see.
