```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in `6556d529..HEAD` to the goal of the decision record (lens code-scope).

**Decisions** (decision record alone; it has no `Added after Discussion` entries)
- G1, the "To do" line: let the tackler judge a stop whose HEAD is detached at a chain commit.
- The rest of the `## Goal` text is background. The `54a7eba4d` discard is already landed. The killed-leader case is an example of G1, not a separate request to clean or restore the worktree.

**Changes and what each traces to**

| # | Change | Traces to |
|---|---|---|
| 1 | `internal/shedworktree/shedworktree.go`, `Snapshot`: an empty branch for a detached HEAD under a standing marker, plus its doc comment | G1. `settleFresh` failed only on this read, and both the spawn read and the tamper read in `internal/loomcli/drivewiring.go:269,369` use it. |
| 2 | `internal/sheddriver/tacklerrecords.go`: "Branch is empty when HEAD is detached" | Forced by 1, which gives the recorded field a new value. |
| 3 | `internal/shedarbiter/edits.go`, `readEdits`: a moved detached HEAD is a problem | Forced by 1. `ArbiterSeam` shares `Snapshot` (`shedworktree.go:24`), so the arbiter now spawns where `settleFresh` in `call.go` used to refuse. Without the check, a resume over a commit that `RestoreDetached` leaves on no branch would be accepted. |
| 4 | `internal/shedarbiter/doc.go`: no commit on a detached HEAD | Forced by 3. |
| 5 | `contracts/stencils/loom/loom-fragment-arbiter-fix.md`: make no fix on a detached HEAD, and the matching hand-on sentence | Forced by 1 and 3. The old text told the arbiter to commit "on the branch you found", which such a worktree lacks. No existing rule is dropped or weakened. |
| 6 | `internal/shedworktree/shedworktree_test.go`: renamed test, with snapshot assertions on a branch, detached without a marker and detached with one | Test of 1. The old `Changes()` assertions stay. |
| 7 | `internal/shedarbiter/call_test.go`: detached row, `atSpawn`, and the no-commit-reads check | Test of 3. The existing rows keep their assertions. |

**Changes per decision**
- G1: built by change 1, with 2 to 7 forced by it or testing it.

**Points checked that are not findings**
- The marker condition narrows "any stop whose HEAD is detached" to G1's own wording, "detached at a chain commit". `gateChainCommit` writes the marker before it checks the commit out (`internal/landingshed/finalize_batch.go:619,655`), and `onChainCommit` in `internal/gatecli/testcounts.go` defines a chain commit the same way. A hand-made detach stays refused, which G1 does not ask to change.
- The dirty worktree is still not cleaned, and Finalize still halts on it. G1 asks for the stop to be judged, not cleared.
- No `Pattern-Departure:` trailer is present, and I found no difference from the goal that needs one.

**Findings:** none. No change is unrequested scope, and no decision is left unbuilt.

**Tool calls:** none made. No throwaway repository was created.
