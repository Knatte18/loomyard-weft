---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shedarbiter/edits.go#readEdits
    summary: "The branch-switch problem text prints an empty branch name, which this diff made a legal value: a worktree detached at spawn and on a branch afterwards reads `the arbiter left branch \"\" for \"task\"`, and the reverse reads `left branch \"task\" for \"\"`."
    fix: "In internal/shedarbiter/edits.go add an unexported function, for example `headPlace(branch string) string`, that returns `a detached HEAD` for an empty branch and `branch %q` otherwise, with a doc comment. In the `current.Branch != spawned.Branch` check of readEdits, build the problem as `fmt.Sprintf(\"the arbiter left %s for %s\", headPlace(spawned.Branch), headPlace(current.Branch))`. The existing TestCall_Edits row for a branch switch asserts only `left branch`, which this text still contains, so no test changes and none is added."
  - id: F2
    severity: NIT
    class: consistency
    origin: handler
    location: internal/shedarbiter/call_test.go#TestCall_Edits
    summary: "The new `spawnDetached` branch asserts that the package's own code called neither IsAncestor nor CommitLog, which scribe:testing rules out (assert on calls only for an outside dependency); the row already asserts the verdict, cause, reason and absent commits."
    fix: "In TestCall_Edits remove the `if tt.spawnDetached` block with its ancestorArgs and logArgs assertion, and its comment, and make the remaining check `if !tt.spawnDetached && tt.after.Head == moved.Head`. Keep the row and its other fields: with `descends` true and `commits` set, reading readEdits without its detached check gives a resume listing the commit, so the row's wantVerdict and wantCommits should still fail. That is unverified by a run."
---

The diff makes the change the goal asks for.
`Snapshot` was the only read that stopped `settleFresh`, and the later tamper comparison reads through the same function.
`lym gate test` passed tier0 for `internal/shedarbiter` and `internal/sheddriver`, and tier1 for `internal/shedworktree`.

The focus questions settle as follows:

- **Condition.** "Detached and marker stands" is the right reading of "detached at a chain commit".
  `gateChainCommit` writes the marker before it checks the commit out, and `onChainCommit` in `internal/gatecli/testcounts.go` uses the same test.
  A stale marker on a branch records the real branch, and a detached HEAD with no marker is still refused.
  A marker naming another branch changes nothing, since the snapshot never uses its content.
- **Restore between snapshot and comparison.** The driver compares right after the verdict, before any step runs `Shed.Restore`.
  A restarted driver settles an open attempt before it steps.
  A person who cleans or restores the worktree while an attempt is open makes the comparison hand the stop back, as it already did for a worktree on a branch.
- **End to end.** A dirty marked worktree halts at Finalize with its paths and way forward in the reason, and the tackler reads that reason.
  A resume that changes nothing stops at the same key and goes to the arbiter; a hand-back goes to the arbiter and then to the parent.
  The tackler may run no git command that changes anything, so its prompt needs no rule for a detached HEAD.
- **Arbiter texts.** The code, the stencil and `internal/shedarbiter/doc.go` agree on a commit, a checked-out branch and an uncommitted edit.
  Only the message in F1 lags.
- **Stale statements.** None found.
- **Tests and commits.** The real snapshot read is tested on a branch, detached with no marker and detached with one.
  The tackler call treats the snapshot as opaque, so no tackler row is missing.
  The `Root-Cause:` trailer names the defect the diff removes.

### [LOW] The branch-switch message names an empty branch

**Location:** `internal/shedarbiter/edits.go`, `readEdits`, the `current.Branch != spawned.Branch` check

**Issue:** `Snapshot` now returns an empty `Branch` for a marked detached HEAD, but this message still formats both sides as branch names.
An arbiter spawned on a detached HEAD whose worktree is on a branch afterwards gives `the arbiter left branch "" for "task"`.
`conclude` and `handOnWith` pass that text on as the hand-on's reason and into the parent's question, so the parent never reads that HEAD was detached.
The verdict itself is right.
The lenses code-correctness and code-affected-set both raised this.

### [NIT] A test asserts which of the package's own reads were not made

**Location:** `internal/shedarbiter/call_test.go`, `TestCall_Edits`, the `tt.spawnDetached` block

**Issue:** The block pins the order of the checks inside `readEdits`, not a result.
A version that read the commits and still handed the resume on with the same reason and no listed commits would fail it.
The row's verdict, cause, reason and commits already hold the behaviour.

## Rejected

- A batten arbiter can now spawn while a live Finalize holds the worktree detached, and the later restore hands its resume on: before the diff the same spawn was refused outright, so nothing got worse.
- No test kills a leader during a batch gate and resumes to a tackler verdict: the changed read is tested over a real hub, and the call and comparison around it are unchanged.
- An arbiter's commit on a detached HEAD is not listed under `commits`: the hand-on names both the old and the new HEAD, so the parent can find it.
- `Snapshot` now fails on an unreadable marker even on a branch: the error names the marker read, and an unreadable file there is a real fault.
