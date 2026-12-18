```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which traces each change in the diff to the goal points of the board entry.

**Decisions.** The answer key is the decision record alone. Its `## Goal` holds the board entry, and the record has no `Added after Discussion` entries.
- **G1:** have the fork-command check treat a here-document body as data unless the here-document feeds a shell.
- **G2:** add the issue's case to the check's tests.

**Per change:**
- **C1. Skip the body.** In `internal/burlerengine/shellwords.go`, splitting no longer produces segments for a here-document body. This covers the `hereDocument` type, `readsDelimiter`/`stripsTabs` reading the delimiter word, the line's `hereDocuments`/`lineStart`, `endOfHereDocumentBodies` and the skip in the newline case. Traces to G1.
- **C2. Keep the body when it may feed a shell.** In `shellwords.go`, `shellCodeRunners` and `mayRunShellCode` keep the body read as commands when the line may run it as shell code. Traces to G1's "unless the heredoc feeds a shell" clause.
- **C3. Arithmetic counter.** In `shellwords.go`, the `arithmetic` counter on `((`/`))` is gated so that `<<` inside `(( ))` opens no here-document. This is forced by C1. Without it, C1 would read `$((1 << 2))` as opening a here-document and skip every later line of the command, so the change would introduce a missed-invocation regression.
- **C4. Prose updates.** These are forced by C1 and C2, since the existing text described the old behaviour or no longer matched the code:
  - the new sentence in the `mutatingGitCommands` doc (`cluster.go:152`);
  - the three new lines in `doc.go`;
  - the `splitShellSegments` doc lines (`shellwords.go:278-280`);
  - the reworded comment on `compound = true` (`shellwords.go:398`).
- **C5. Tests.** These are the new rows in `TestFirstMutatingGitCommand` (`cluster_test.go:636-644`).
  - The row "quoted here-document body read as data is not mutating" (`cluster_test.go:636`) reproduces the issue's `done <<'LIST'` loop with a `git mv app/s /r/_lym/s` body line. It traces to G2.
  - The other rows pin C1, C2 and C3, so they are forced by those changes: the apostrophe body, `<<-`, two here-documents on one line, a call after the end line, `bash`, `| /bin/sh`, `$SHELL`, and the arithmetic shift.

**Per decision:**
- **G1** is built by C1 and C2, with C3 and C4 forced by them.
- **G2** is built by C5's issue row at `cluster_test.go:636`.

**Findings:** none. Every change traces to G1 or G2 or is forced by a traced change, and both goal points are built. No commit in the range carries a `Pattern-Departure:` trailer, and none is needed.

One note outside this lens, for the correctness lens: `mayRunShellCode` matches a shell name in any word of the line, not only on the command the here-document feeds (`shellwords.go:489-494`). That keeps more bodies read as commands than G1 strictly asks for, which errs toward reading too much rather than missing a git command. It is not a scope finding.

I made no tool calls and created no throwaway repositories.
