# Let the operator or an orch correct a running beam project's body

Once a beam project had its project record, the board refused every edit of its body, so nobody could fix a typo while the beam ran.

The operator or an orch can now correct the body with `lym board upsert`, from the time the record exists until the run reaches Finalize.
The correction does not reach the project record, which is what the runs under the beam read.
The upsert's record warning says so and names `lym loom decision add <slug>` for a change of scope.

Other sessions are still refused.
The refusal now names both routes: `lym loom decision add` for a scope change, and the operator or an orch for a wording correction.

Closes #435

## Design decisions

- The board checks who writes, not what changes.
  It cannot tell a wording fix from a scope change, so "wording only" is a rule for the writer, backed by the warning.
- Any orch may make the correction, not only the one that drives the beam.
  The board does not check that an orch acts on the operator's word.
- A replayed board commit names no writer.
  A body change replayed onto an entry that holds its project record is accepted only if the commit's parent held the record too, since the local write then checked its writer.
  A body edit made before the record existed locally is refused if origin holds the record by the time of the replay.
- The replay skips the run lock's body refusal in `checkRunLocks`, for removals too, and judges each entry's own body change in `changeEntry`.
  Without this, one applied correction would make every later change in the replay fail against origin.

## To check by hand

- The orch role contract, `contracts/orchrole/role-beams.md`, forbade any body edit once the project record existed.
  Check that its new wording matches what the board enforces.
- The replay waives the record lock for a writer it cannot check, in `internal/boardengine/replay.go`.
  Check that the parent-held-the-record condition in `changeEntry` is enough to stand for that check.

## Merge danger

**Door:** two-way
**Blast radius:** board
