---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/shellguard/readonly.go:38
    summary: The read-only lym row lets every quarry subcommand through, so a read-only session can now change any worktree file with lym quarry move.
    fix: "In internal/shellguard/readonly.go, change the lymReadOnlyAllowed entry \"quarry\": nil to \"quarry\": {\"expand\", \"glyphs\", \"probe\", \"resolve\", \"toc\"}, so move is refused while the reads and the probe still pass; reword the comment above the map so it no longer implies every quarry call is a read. In internal/shellguard/rows_integration_test.go, add rows to the read-only-lym block beside board_get: {\"read-only-lym\", \"quarry_resolve\", \"lym quarry resolve a#B\", false} and {\"read-only-lym\", \"quarry_move\", \"lym quarry move a#B b.go\", true}. Unverified: that no other read-only table (for example a codex rendering of the same row) lists quarry on its own; the read-only rows are built from lymReadOnlyAllowed in readonly.go, which is all I read."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/quarrycli/move.go:611
    summary: Two spellings of one file that filepath.Clean does not unify (a symlink, a hard link, a case difference on a case-insensitive filesystem) take the cross-file branch, and the source write then overwrites the destination write, so the block ends up in neither file.
    fix: "In moveLines, after both paths are known, decide same-file by identity, not by string: Lstat-free, use repo.Stat(sourceFile) and repo.Stat(destinationFile) (when the destination exists) and os.SameFile on the two FileInfo values; take the Within branch when either the cleaned strings match or os.SameFile reports true. Add a row to TestCommand_Move_RewritesFiles whose fixture adds a symlink sub/link.go to a.go (created in the subtest with os.Symlink under root) and moves sub/a.go:3-4 to sub/link.go, asserting sub/a.go ends with the block moved after func Bar, as the SpanWithinFile row does. Unverified: that os.Root.Stat follows a symlink inside the root on every platform the gate runs; Go documents Root.Stat as following links that stay in the root."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/quarrycli/move.go:679
    summary: A self glyph such as internal/linemove# resolves found with a listing and no symbols, so result.Symbols[0] panics and the verb prints a stack trace instead of a JSON refusal.
    fix: "In moveSourceOf, replace the StatusFound check with one that also requires len(result.Symbols) == 1, and for a found result without one symbol return an error such as \"%s names a directory or file, not one declaration; a move takes a glyph naming exactly one declaration, or path:start-end\". Add a row to TestCommand_Move_RewritesFiles: name SelfGlyphRefused, args move sub# sub/c.go, wantFiles both fixture files unchanged, wantExit 1."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/quarrycli/move.go:663
    summary: A glyph naming a member of a grouped const, var or type block moves a bare spec without its keyword, which does not compile, and a glyph naming one name of a multi-name spec moves every name on it, though the help says the glyph names one declaration.
    fix: "In moveSourceOf, after a found glyph, refuse a span that is not one standalone declaration, with an error naming path:start-end as the way forward. Two checks, both language-agnostic: (a) read the source file and refuse when the first line of symbol.Signature does not appear verbatim in the span's lines (quarry renders a grouped member's signature with the group's keyword, as internal/shellguard#SwitchNone answers \"const SwitchNone Switch = \\\"\\\"\" for the line SwitchNone Switch = \"\"); (b) call planglyph.TOC on the source file and refuse when another symbol of that file has a start or end line inside the span (internal/testkit/scankit#startDir and #startDirErr share line 148). State in the move help's source paragraph that a member of a grouped declaration, or one name of a multi-name declaration, is refused and moves by path:start-end. Add a row to TestCommand_Move_RewritesFiles with a fixture holding const ( A = 1; B = 2 ) on separate lines and args move sub#B sub/c.go, wantExit 1 and both files unchanged. Unverified: that quarry renders every grouped member's signature with its keyword (seen for one const only), and the exact shape of planglyph.TOC's answer for a file target (internal/planglyph/repo.go:119, not read past its signature)."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/quarrycli/move.go:637
    summary: repo.WriteFile truncates before writing, so a failed or partial destination write loses the destination's original content, against the comment's promise that the block is never in neither file and the change description's claim.
    fix: "In moveLines, replace each repo.WriteFile call with a write to a temporary sibling under the same os.Root (repo.OpenFile on <file>.lymmove-tmp with O_CREATE|O_EXCL|O_WRONLY, write, Close) followed by repo.Rename onto the target, removing the temporary with repo.Remove on any error; copy the existing file's mode onto the temporary with repo.Chmod before the rename, since a new file otherwise takes 0o644. Put this in one helper in move.go used by both the Within and the Between branches. Unverified: whether PATTERN-lym-files requires such a temporary to be created through lymtemp; a sibling inside the worktree that is renamed away at once may need its name to come from lymdirs."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/quarrycli/move.go:625
    summary: MkdirAll creates a missing destination's directories before linemove.Between can refuse the span, so a refused move leaves new directories in the tree.
    fix: "In moveLines, keep only the not-exist detection in the switch (leave destinationContent nil), call linemove.Between first, and run repo.MkdirAll(filepath.Dir(destinationFile), 0o755) after Between succeeds and before the destination write. Add a row to TestCommand_Move_RewritesFiles: args move sub/a.go:9-12 new/dir/x.go, wantExit 1, both files unchanged, and assert new does not exist under root (add a wantAbsent []string field checked with os.Stat, or a single extra check for this row)."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/quarrycli/move.go:705
    summary: "A malformed destination suffix (c.go:, c.go:x, c.go:3-5) becomes part of the file name, so a stray file is created and appended to, and c.go:0 silently appends instead of being refused."
    fix: "Change moveDestinationOf to return an error: when the destination has a colon whose suffix is empty, not an integer, or below 1, return an error such as \"%s: a destination line is a number from 1; give path or path:line\"; keep path alone (no colon) as the append form. Thread the error through moveLines before any file is opened. Add rows to TestCommand_Move_RewritesFiles for args move sub/a.go:3-4 sub/c.go:3-5 and move sub/a.go:3-4 sub/c.go:0, each wantExit 1 with both files unchanged."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/linemove/linemove.go:211
    summary: cut drops at most one neighbouring blank line, so a gap with several blank lines keeps more than one and a cut followed only by a trailing blank line leaves a blank last line, against doc.go's blank-line rules.
    fix: "In cut, after marking the span's lines, extend the dropped set over the run of blank lines on each side: count the blank lines directly before and directly after the span; when the span touches the start of the text, or the end of the text, or the trailing run reaches the end, drop every blank line of the run on that edge; otherwise keep exactly one blank line of the combined gap and drop the rest. Add rows to TestBetween: source a\\n\\n\\nf\\n\\nb\\n with span 4-4 wanting source a\\n\\nb\\n, and source a\\nf\\n\\n with span 2-2 wanting source a\\n."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:1483
    summary: The quarry entry still opens by calling the module read-only repository queries and lists lym quarry toc|glyphs|resolve|expand, while the lines the diff adds say move is no query.
    fix: "In docs/overview.md, reword the quarry entry's opening so it names read-only repository queries plus one verb that writes, and change the verb list to lym quarry toc|glyphs|resolve|expand|move."
  - id: F10
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The Merge danger section's blast radius, quarry, names less than the diff can break: the diff changes the edit rule in every session's shell-guard notice and the edit directive every role's prompt carries, and the new verb reaches read-only sessions."
    fix: "In _lym/landing/summary.md, change the line **Blast radius:** quarry to **Blast radius:** roles."
  - id: F11
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/linemove/linemove.go:194
    summary: withBreak adds a bare newline even in a CRLF text, so a CRLF block or destination whose last line lacks a break gets mixed line endings, against the change description's claim that a CRLF file stays CRLF.
    fix: "Give withBreak a second parameter, the break to add, and pass breakOf of the nearest line that has a break: in blockOf the block's first line, in insert the destination's line before previous (or the block's first line when previous is the only line). Add a row to TestBetween: source f\\r\\n\\r\\ng with span 3-3 and destination x\\r\\n at Append, wanting destination x\\r\\n\\r\\ng\\r\\n."
  - id: F12
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/shellguard/rows.go:82
    summary: The shell guard's edit rules and internal/editdirective/doc.go say to move a block to another file, while both edit-directive stencils and the help say to another file, or within one.
    fix: "In internal/shellguard/rows.go, change \"move a declaration or a line span to another file with lym quarry move\" to \"move a declaration or a line span to another file, or within one, with lym quarry move\" in both editToolsRule and codexEditToolsRule; in internal/editdirective/doc.go line 12, change \"to another file with `lym quarry move`\" to \"to another file, or within one, with `lym quarry move`\"."
  - id: F13
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/quarrycli/verbs_test.go:4
    summary: The file header says every verb reaches quarry.TOC, Glyphs, Resolve or Expand, which read files, but move by path:start-end reaches none of them and writes files.
    fix: "Replace header lines 4-5 with: The queries reach quarry.TOC, Glyphs, Resolve or Expand, which read files, and move writes only under the fixture's t.TempDir(); nothing here spawns a process, so this file stays in tier 0."
---

### [BLOCKING] A read-only session can write files through lym quarry move

**Location:** `internal/shellguard/readonly.go:38`
**Issue:** `lymReadOnlyAllowed` maps `"quarry"` to `nil`, which lets every subcommand through.
The row's contract, at `readonly.go:13-14`, is that every lym verb but the reads is refused, so a read-only session writes only its one output file.
The diff adds `move`, quarry's first verb that writes, without narrowing this entry.
So every session launched with `ReadOnly`, the reviewer roles among them, can now rewrite any file in the worktree.

### [MEDIUM] Same-file detection by string loses the block for a second spelling of one file

**Location:** `internal/quarrycli/move.go:611`
**Issue:** `filepath.Clean` unifies `./` and `//`, but not a symlink, a hard link or a case difference on a case-insensitive filesystem.
Those take the `Between` branch: the destination write adds the block to the shared file, then the source write replaces it with the text the block was cut from (`move.go:637-640`).
The block is then in neither file, which is the outcome the write order exists to prevent.

### [MEDIUM] A self glyph panics the verb

**Location:** `internal/quarrycli/move.go:679`
**Issue:** `lym quarry resolve internal/linemove#` answers `status: found` with a `listing` and no `symbols`, matching quarry's `ResolveResult` contract (`answer.go:264-277`).
`moveSourceOf` indexes `result.Symbols[0]` after checking only the status, and neither `clihelp` nor `cmd/lym` recovers a panic.
The agent therefore gets a stack trace, not the JSON refusal the verb promises.

### [MEDIUM] A grouped or multi-name declaration moves as a fragment

**Location:** `internal/quarrycli/move.go:663`
**Issue:** quarry reports `internal/shellguard#SwitchNone` as lines 20-21, inside the `const (` group at `rows.go:19-23`.
Moving it leaves a bare `SwitchNone Switch = ""` in the destination, with no keyword, and that does not compile.
`internal/testkit/scankit#startDirErr` spans `var startDir, startDirErr = os.Getwd()`, so moving it moves `startDir` as well.
The help says the glyph names one declaration, and the verb neither refuses these glyphs nor warns about them.

### [LOW] A failed destination write loses the destination's content

**Location:** `internal/quarrycli/move.go:637`
**Issue:** `Root.WriteFile` truncates the file before it writes.
A failure partway through, such as a full disk, leaves the destination short of its old bytes.
The comment at `move.go:636` and the change description both say a failure never leaves the block in neither file, but such a failure loses the destination's other content.

### [LOW] A refused move can still create directories

**Location:** `internal/quarrycli/move.go:625`
**Issue:** `MkdirAll` runs before `linemove.Between` validates the span.
So `lym quarry move sub/a.go:9-12 new/dir/x.go` refuses the move but leaves `new/dir` behind, against the help's claim that a refused move leaves the tree as it was.

### [LOW] A malformed destination line creates a stray file

**Location:** `internal/quarrycli/move.go:705`
**Issue:** when `strconv.Atoi` fails on the suffix, `moveDestinationOf` falls back to the whole string as the path.
So `sub/c.go:3-5`, an easy slip for an agent that just wrote a source span, creates and appends to a file named `c.go:3-5`.
A destination of `sub/c.go:0` equals `linemove.Append`, so the block is appended silently.

### [LOW] cut keeps extra blank lines that doc.go says it closes

**Location:** `internal/linemove/linemove.go:211`
**Issue:** `cut` drops at most one blank line next to the span (`linemove.go:217-223`).
With `a\n\n\nf\n\nb\n` and span 4-4, two blank lines are left together.
With `a\nf\n\n` and span 2-2, a blank last line is left.
`doc.go` promises the gap closes to at most one blank line and that a cut at the end leaves no blank last line.

### [LOW] The overview's quarry entry still calls the whole module read-only

**Location:** `docs/overview.md:1483`
**Issue:** the entry opens with read-only repository queries and the verb list `toc|glyphs|resolve|expand`.
The lines the diff adds below it then say `move` is no query, so the opening sentence no longer describes the module.

### [LOW] The blast radius understates what the change reaches

**Location:** `_lym/landing/summary.md`
**Issue:** `quarry` covers the verb itself.
The diff also changes the edit rule in every session's shell-guard notice and steers (`rows.go:82,86`) and the edit directive in every spawned role's prompt.
It also opens a write path into read-only sessions (F1).

### [NIT] An added line break is LF in a CRLF text

**Location:** `internal/linemove/linemove.go:194`
**Issue:** `withBreak` appends `"\n"` whatever the text's style.
A CRLF block or destination whose last line has no break therefore gets one LF ending, against the change description's claim that a CRLF file stays CRLF.

### [NIT] The edit rule and the editdirective doc omit the within-file move

**Location:** `internal/shellguard/rows.go:82`
**Issue:** `editToolsRule`, `codexEditToolsRule` and `internal/editdirective/doc.go:12` say only "to another file".
The stencils and the help say "to another file, or within one", and `editdirective/doc.go` says every engine copy carries every rule it lists.

### [NIT] The verbs_test.go header no longer holds for move

**Location:** `internal/quarrycli/verbs_test.go:4`
**Issue:** the header says every verb reaches quarry's read functions.
`move` by `path:start-end` reaches none of them, and it writes files.

## Rejected

- code-scope F1 (the same-file move is unrequested scope): a same-file source and destination must be handled one way or another, either by `Within` or by a refusal. Without either, the cross-file path loses the block, as F2 shows. The goal's "between files" doesn't forbid it, and the help and directives state it consistently.
- The verb has no `Root-Cause:` trailer: the board entry reports friction and asks for a new verb, not a bug fix, so the trailer rule doesn't apply.
