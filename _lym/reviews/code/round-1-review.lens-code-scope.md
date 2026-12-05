```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which traces each change in the diff to the decision that asks for it.

**Per change:**
- **C1: new file `internal/shedrecipe/entries_describe_integration_test.go`.** This is the diff's only hunk: a tier-1 test, `TestDescribeEntry_CleanGateAsksToUndoAStrayEdit`, plus its file header. It traces to G1.
  - It calls `tiergate.Require(t, 1)` (line 26).
  - It makes a dirty git worktree (lines 29–36).
  - It runs `describeEntry` with `gatesCfg("clean", 3)` (line 40).
  - It runs the `clean` entry of the table the seat runner received, and checks for the undo gate's findings and that the plain gate's "Commit each one" text is absent (lines 48–67).

**Per decision** (the decision record alone is the answer key; its `## Goal` board entry has one Work point and the record has no `Added after Discussion` entries):
- **G1:** "Add one tier-1 test in `internal/shedrecipe` that runs `describeEntry` on a dirty worktree and checks it uses the undo clean gate" (`_lym/discussion/decision-record.md:14`). C1 builds it, and it is the only test the diff adds, so "one" holds.
- **Added after Discussion entries:** none.

**Findings:** none. Every change traces to G1, and C1 builds G1. The diff changes no production code, stencil, doc or PATTERN file, so no traced change leaves another edit undone. The commit `2f68f7258` has no `Pattern-Departure:` trailer, and none is needed.

Throwaway repositories created: none.

Tool calls: none; the inherited context already held the diff, the decision record and the commit message.
