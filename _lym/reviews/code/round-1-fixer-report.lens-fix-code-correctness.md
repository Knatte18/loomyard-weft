```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (fix-code-correctness lens).

**MEDIUM** — `internal/loomshed/aheadscope.go`, the record-read error's way forward (`restore it with git -C <dir> checkout HEAD -- plan-ahead.json`).

The step can be a no-op, because `HEAD` can already hold the unreadable bytes, and the message names no fallback.

- Every status transition stages `LoomDurableDirRel()` whole (`internal/loomcli/wiring.go`, `statusCommitPathspec`: "The durable directory is staged whole"), and `plan-ahead.json` lives in that directory.
- Take a record that is already corrupt when a transition persists, such as the move into Plan-Write or a later `resume` or step. That commit records the corrupt file.
- `git checkout HEAD -- plan-ahead.json` then restores the same bytes. The following `lym loom goto --to Ahead-Check` fails in `startOver`, which reads the record first, so the run stays stuck.
- A repository precedent covers this case: the `internal/fabricengine/origin.go` refusal says to use `git checkout HEAD --` only while the damage is uncommitted, and otherwise to restore from the earlier commit that `git log -1 -- <path>` leads to.
- The "a record that does not decode" test row asserts only the substring, so it does not catch this.
- Not established: whether the particular failed transition itself commits. The pathspec alone shows that any later commit over a corrupt record captures it.

I found nothing else:

- `setAheadScope` and both of its callers hold for the skip, merged, error and no-record inputs.
- The new `checkPartPlan` signature is updated at both call sites.
- The listing errors' `goto` clears a regular file through `os.RemoveAll`.
- Each added test has an assertion that failed in the red check the parent ran.

Tool calls (4):

1. `git log`/`check-ignore` in `_lym/loom`, plus a grep for the record's committers: my context did not show whether the record is tracked.
2. `git ls-files` in the records worktree, plus a grep of the commit-status seam: needed to see what gets committed.
3. A grep for `loomCommitStatusDeps` and `CommitRecord`: needed to find the status commit's paths.
4. `statusCommitPathspec` and `dependencyAwait.mark`: needed to confirm the durable directory is staged whole.
