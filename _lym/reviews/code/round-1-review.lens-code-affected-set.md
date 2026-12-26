```yaml
lens: code-affected-set
outcome: reported
```

Task: affected set of the diff over `6556d529..HEAD` (lens code-affected-set).

**Affected set, per change**

1. `shedworktree.Snapshot` accepts a marked detached HEAD and returns an empty `Branch`.
   - `loomcli/drivewiring.go:269` (tackler spawn) and `:369` (tamper comparison): covered. Both go through the same function, and `Equal` compares the empty branch like any other value.
   - `loomcli/arbiter.go:214` and `battencli/drive.go:457` (arbiter seam): the read is covered. The message built from it is not, see finding 1.
   - Batten's tackler (`battencli/drive.go:464`) has no snapshot: unaffected.
   - `ReadHeadDetached` and its other callers, `battencli/catchup.go:429` and `gatecli/testcounts.go:139`: unchanged. They read detached and marked the same way.
2. `WorktreeSnapshot.Branch` may be empty in `attempt.json`.
   - The readers are `Equal`, `worktreeChangedBy`, `readEdits` and the attempt readers. No other production code reads `.Branch` from an attempt.
   - The key and file shape are unchanged, so old attempts still read. Covered.
3. `readEdits` has a new problem for a moved detached HEAD.
   - `conclude`, `handOnWith` and `appendTo`: covered. No commits are listed, so the "committed on the task branch" text is not printed for one.
   - The neighbouring branch-switch message at `edits.go:53-55` is not covered, see finding 1.
   - `internal/shedarbiter/doc.go`: covered.
4. `loom-fragment-arbiter-fix.md`.
   - It is loaded only by `internal/shedarbiter/prompt.go:34`, for loom and batten alike.
   - No existing rule in it is dropped or weakened. The new bullet is an exception to "commit on the branch you found", and it agrees with `readEdits` and `doc.go`.
   - `loom-template-arbiter.md` defers to "the edit rules": still true.
   - `docs/overview.md:2604` and `loomcli/doc.go:311` say the arbiter "may make one fix of its own, committed on the task branch": permissive summaries, still true.
5. `TestArbiterSeam_Changes` renamed.
   - The old name remains only in `docs/research/speed/test-time-measure-2026-11-27/report.md:217`, a dated measurement. It is correct to leave it.
6. Tests asserting snapshots (`tacklerrecords_test.go`, `tackler_test.go`, `drive_test.go`, `call_test.go`): none asserts that a marked detached HEAD is refused. Covered.
7. PATTERN entries: no declared changes, and no `pattern/` text describes the snapshot or requires a branch. Nothing is stale.
8. Commit messages: the `Root-Cause:` trailer names the `CurrentBranch` read that the diff replaces, which is the real defect. There is no departure, no loosened check and no improvement claim.

**Findings**

1. LOW, `consistency`, `internal/shedarbiter/edits.go:53`.
   - Summary: the branch-switch problem text was not adapted to an empty spawn branch, which this diff makes possible. A worktree detached at spawn and back on its branch afterwards gives `the arbiter left branch "" for "task"`.
   - Why it matters: that text goes to the run's parent as the hand-on's reason and question. It names no detached HEAD, and it blames the arbiter for leaving a branch that never existed.
   - How it is reached: someone follows Finalize's own way forward while the arbiter works, or a batten arbiter spawns while a live Finalize has the worktree detached and then restores it.
   - Fix: word an empty branch as a detached HEAD in that message, for either side.
   - Evidence: `internal/shedarbiter/edits.go:53-58`, `internal/shedworktree/shedworktree.go:75-84`, `internal/battencli/drive.go:457`, `internal/landingshed/finalize.go:353`.

**Tool calls**

1. Grep for the stencil's phrases, attempt-snapshot field reads and prose on worktree snapshots or a killed leader. My context had only the type's users, not field reads or those phrases.
2. Grep for the tackler recipe descriptions, the old test name and every `shedworktree` reference, docs included. My context lacked the doc references and the recipe texts.

I created no throwaway repository.
