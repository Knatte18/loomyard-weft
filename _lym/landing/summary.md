# Bound what an implementer reads before its first edit

An implementer was told to read every file named by its work unit's target list and `**Uses:**` list before editing.
A long target list therefore cost a large read before any work began.
The read step now reads what the unit changes, and of what it only uses, just the spans its edits need.

## What changes

`contracts/stencils/weaver/weaver-template-batch.md` and `contracts/stencils/webster/webster-body-implementer.md` carry the same bounded rule:

- One message before the first edit reads each member target's own span and each file target whole.
- Of a package target, it reads the files the unit's text says it changes.
  When the text names none, the implementer lists the package's directory before that read.
- A `Create` target that does not exist yet needs no read.
- Of a `Uses:` entry, only the spans the edits need are read, never the whole file; the implementer decides which before the first edit.
- A span missed up front is read in one further message, never as a whole file.

The Webster stencil's opening line no longer asks for every target and `Uses:` file in one turn.
It points to the bounded step instead.

Two enforcement tests gain an allowlist entry for `docs/research/platform/account-dir-trials/`:
`internal/fslink/linkcalls_enforcement_test.go` and `internal/lymcwd/enforcement_test.go`.
Those trials are `//go:build ignore` binaries built only by their `run.sh`, like the allowlisted `landlock-trials/`.
They link a stand-in config directory's files and take their scratch directory as working directory, and make no lym link and resolve no lym root.
The entries match the ones `main` already holds.

## Design decisions

- The bound is on what is read up front, not on what may be read at all: a missed span is still readable in one further message.
- The `Uses:` spans are chosen before the first edit, so the up-front message stays one message.
- The gate's own target-list lines are untouched; this change covers only the read rule.

## To check by hand

- `internal/fslink/linkcalls_enforcement_test.go` and `internal/lymcwd/enforcement_test.go`:
  the added allowlist entries are outside this change's subject and may conflict with `main`'s entries on merge.
- The Weaver stencil, step 2, and the Webster stencil, the read paragraph of the card step:
  "decide which spans before the first edit" sits beside "a missed span is read in one further message";
  check the two read as one rule, not as a contradiction of the one-read-round instruction.

## Merge danger

**Door:** two-way
**Blast radius:** stencils
