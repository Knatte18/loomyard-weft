---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

## Changes

- F1 and F3 (one group, commit `c5b477682`): both stencils' step 2 now read a package target's files as those the card's text says it changes, found by listing the package's directory when the card names none.
  A `Uses:` entry is read in the same up-front message, only as the spans the edits need; a member as its span, a file or package entry as spans.
  The Webster header at `webster-body-implementer.md:8` says "of what it only uses, the spans its edits need".
  The change description's matching bullets carry the same wording.
- F2 (commit `9b04b4032`): the `account-dir-trials/` row at `internal/fslink/linkcalls_enforcement_test.go:29` is main's line byte for byte.
  `internal/lymcwd/enforcement_test.go` is unchanged.
  The change description names the allowlist entries outside `## Merge danger`.
  `lym gate test ./internal/fslink` passed in tier0 (28 of 28).
  No test was added or changed, so no red-check applies.
- Self-check follow-ups (commit `0cb33dffa`, stencils; the summary is outside git): a span missed up front is read in one further message, never as a whole file;
  the Webster header clause gets its connective;
  the summary's package-target bullet and its Design decisions bullet agree with the stencils.

`lym loom validate-description` and `lym loom lint-comments` both report ok.

## Self-check

- fix-code-correctness: no findings.
- fix-affected-set: no findings.
- fix-consistency, LOW, summary line 9 still said "the files the change touches": fixed.
- fix-consistency, LOW, summary Design decisions bullet still said "on demand": fixed.
- fix-proposal, MEDIUM, no move when a `Uses:` span is missed mid-edit: fixed with the one-clause fallback in both stencils.
- fix-proposal, LOW, directory listing a call of its own: no change, since the stencil says the listing comes before that read and the finding concedes the text is not wrong.
- fix-proposal, LOW, ungrammatical Webster header: fixed.

No fork returned without a report.

## Disputed

None.

## Deferred

None.

## Rulings

None.
