---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "Check (b) as proposed refuses every symbol with a line inside the span, so an interface or class with members could never move by glyph. A member of the moved declaration and a declaration around it are now let through; any other symbol sharing a line is refused."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed-differently
    reason: "A one-line block with no break is its own first line, so taking the break from the block's first line adds LF and fails the proposed CRLF row. blockOf takes the break from the source line before the block's last line."
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
---

## Unverified facts the findings named

- F1: the read-only rows are built from `lymReadOnlyAllowed` in `internal/shellguard/readonly.go`; the `quarry_move` row passes through them.
- F2: `os.Root.Stat` follows a link inside the root; the `SpanToLinkOfItsOwnFile` row shows it on the gate's Linux host. No other platform was run.
- F4: a grouped member's signature is the keyword prepended to the spec's own text (`goGroupedConstOrVarSymbols` in quarry's `golang.go`). A file target's `TOC` answer is a one-entry `DirAnswer` whose file entry holds the symbols.
- F5: `PATTERN-lym-files` bars temporaries in the system temp directory. The temporary is a sibling of the target inside the worktree, as `fsx.AtomicWriteBytes` does, and takes no `lymtemp` name.

## Changes

- `internal/quarrycli/move.go` (F2, F3, F4, F5, F6, F7): same-file detection by identity; a found glyph with no single symbol is refused; grouped, multi-name and line-sharing declarations are refused and the help says so; files are replaced through a temporary sibling and a rename; directories are made only after the span is validated; a malformed destination line is refused.
- `internal/quarrycli/verbs_test.go` (F2, F3, F4, F6, F7, F13): rows in `TestCommand_Move_RewritesFiles`, and the file header.
- `internal/linemove/linemove.go`, `linemove_test.go` (F8, F11): a whole blank run closes; an added break follows the text's style. The CRLF row's destination also lacks a final break, so it covers `insert`.
- `internal/shellguard/readonly.go`, `rows_integration_test.go` (F1): the read-only row lists quarry's queries and probe.
- `docs/overview.md` (F9).
- `internal/shellguard/rows.go`, `internal/editdirective/doc.go` (F12).
- `_lym/landing/summary.md` (F10): blast radius `roles`; it also states the new refusals. Not committed; `lym loom validate-description` passes.

Red checks, each with the covered code broken and then restored:

- `SpanToLinkOfItsOwnFile`, `SpanToLinkOfAnotherFile`: identity check and link resolution off; the block was lost or the link replaced.
- `SelfGlyphRefused`: symbol count check off; the test binary failed.
- `GroupedMemberRefused`, `OneNameOfMultiNameSpecRefused`: standalone check off; the move exited 0.
- `GlyphWithMembers`: member exception off; the move was refused.
- `RefusedSpanCreatesNoDirectory`: `MkdirAll` before validation; `new` was created.
- `DestinationSpanRefused`, `DestinationLineZeroRefused`: old fallback restored; the move exited 0.
- `SpanToHardLinkOfItsOwnFile`: second replace off; `sub/link.go` kept the old text.
- `LinkToMissingFileRefused`: refusal off; the move exited 0.
- `CutClosesARunOfBlankLines`, `CutLeavesNoTrailingBlank`, `CRLFTextGainsCRLFBreak`: old cut and break behaviour restored; wrong bytes.
- `read-only-lym_quarry_move`: `"quarry": nil` restored; the call was not denied.

## Self-check

- fix-code-correctness, LOW, a hard-linked destination name kept the old content: fix with own change (the second name is replaced too).
- fix-code-correctness, LOW, a link to a missing file was replaced by a regular file: fix with own change (refused).
- fix-code-correctness, LOW, a write-protected file was rewritten: fix with own change (write permission is asked for before the rename). No test row.
- fix-code-consistency, LOW, the `move` command's `Short` omitted the within-file move: fixed as proposed.
- fix-proposal: no findings; its note outside the lens repeats the missing-file link finding above.

The self-check changes to `move.go` and `verbs_test.go` are one commit after the finding commits.

## Gate findings

The verify command exited 1 because no farm peer could take `tier0`: the farm on septim ran another `lym` build than the hub.
The log tail and a search of the log showed no failed test.
No file was changed for it.
A later `lym gate test`, with no target, ran `tier0` over the diff's scope with no failure; the farm still reported the build mismatch before that run.

## Disputed

## Deferred

## Handed to the parent

## Rulings
