```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced the diff's changes to the decision record's goal points.

**Decisions.** The record is a decision record alone. Its `## Goal` holds one "What to do" point, which offers two alternatives, and the record has no `Added after Discussion` entries. I split the point into its two arms:
- G1: offer a lym verb that moves a declaration or a line span between files.
- G2: name that verb (or an existing one) in the shell guard's refusal and in the weaver's instructions.

**Per change:**
- C1, the new verb `lym quarry move`: `internal/quarrycli/move.go`, the registration and help text in `internal/quarrycli/cli.go`, and the cross-file move `linemove.Between` with its helpers in `internal/linemove/linemove.go` and `doc.go`. Traces to G1.
- C2, the same-file move: `linemove.Within`, the `filepath.Clean(sourceFile) == filepath.Clean(destinationFile)` branch in `move.go` (diff lines 611-620), the help's "or within one" wording, `TestWithin` and the `SpanWithinFile` row. Traces to no decision: G1 asks for a move "between files". See F1.
- C3, the shell guard's edit rule now naming the verb: `internal/shellguard/rows.go` (`editToolsRule`, `codexEditToolsRule`). Traces to G2, refusal arm.
- C4, both engines' edit directive now naming the verb: `contracts/stencils/engine/claude/edit-directive.md`, `contracts/stencils/engine/codex/edit-directive.md`, plus `internal/editdirective/doc.go`. Traces to G2, instructions arm. Every spawned role carries the directive, not only the weaver, but that is the directive's only channel, so it is no scope widening.
- C5, tests of C1: `TestBetween` in `internal/linemove/linemove_test.go`, `testmain_test.go`, `TestCommand_Move_RewritesFiles` and the header comment in `internal/quarrycli/verbs_test.go`. Forced by C1.
- C6, `TestCommand_ExactChildSet` in `internal/quarrycli/cli_test.go`. Forced by C1, because the pinned child set changes.
- C7, `docs/overview.md` (quarry module entry) and `pattern/PATTERN-cli-cobra.md` (the `quarrycli` package-naming deviation now lists `internal/linemove`). Forced by C1: the new import makes the rule document's deviation list stale otherwise.
- The commits carry no `Pattern-Departure:` trailer (`git log` output in context), so no change is excused by one.

**Per decision:**
- G1 is built by C1, with C5, C6 and C7 forced by it.
- G2 is built by C3 (refusal) and C4 (instructions).
- No decision lacks a change.

**Findings:**

- F1 — LOW — scope — `internal/linemove/linemove.go:127` (`Within`) and `internal/quarrycli/move.go:611`
  The verb also moves a block within one file, which the goal does not ask for: it asks for a move "between files".
  Evidence: `_lym/discussion/decision-record.md` Goal, "What to do", "moves a declaration or a line span between files". The diff adds `Within` (diff piece 005, lines 123-148), the same-file branch in `move.go` (diff piece 006, lines 611-620), the help wording "or within one" (`move.go` Long text), and the directive wording "or within one" in both edit-directive stencils.
  This is a judgment call. A same-file move is a natural generalisation and costs one function plus a branch. The handler may reject it as a forced edge case, since without it a source and destination in the same file would otherwise need its own refusal.

I made no tool calls and created no throwaway repository.
