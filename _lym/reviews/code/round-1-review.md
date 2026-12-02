---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: scope
    location: internal/preflight/preflight.go#runStateExemptRels
    summary: "The kept directory is not in the worktree-clean check's exempt list, though kept files are written between a records commit and the check, as the usage directory's are."
    fix: "In internal/preflight/preflight.go, add shedrun.KeptDirRel() to the slice runStateExemptRels returns (the file already imports shedrun and uses shedrun.UsageDirRel there), and add one line to its doc comment naming the kept directory beside the usage directory. Unverified: how fabricengine.Clean consumes the pathspecs and whether a preflight test pins the list's exact members; read both before editing and extend that test's expected list if one exists."
    origin: lens:code-affected-set
---

### [LOW] The kept directory is missing from the worktree-clean exempt list

**Location:** internal/preflight/preflight.go#runStateExemptRels
**Issue:** `runStateExemptRels` names the lym state that the preflight worktree-clean check ignores, among them the usage directory, whose files a session can write between a records commit and the check.
Kept files have the same write pattern: fixer and fix-review report copies during a row, ask copies during any ask update, and the landing record and index row during Finalize.
A kept file written after the last status commit can make the check report the worktree dirty and refuse a resume.
D1 asks that a kept file never count as a dirty path; the diff covers that only through `loomengine.PathsOutsideRunRecords`.
The reach is not fully traced, which is why the severity is LOW.

## Rejected

- Fork `code-correctness` F1 and fork `code-scope` F1, the index row written in `pushParent` before the parent push, with no settle after a held-merge archive: the plan's card 7 places `writeIndexRow` right after `handedOverStop` on purpose and reads D5's "after the parent push" as after the parent-side landing and its hand-off.
  The parent's 2026-12-02 entry drops the protected-branch criterion and builds no later re-settle step, and the only archive of a held parent merge sits after Finalize ended, in teardown, so no Finalize code path exists to settle at.
- Fork `code-correctness` F2, no fix review report copy when the session run returns an error: D4 bounds exactly the sessions that never reach the copy, and a session that failed to run leaves no finished report to keep.
- Fork `code-correctness` F3, a duplicate copy after a resumed fixer session and a non-exclusive create in `KeepLandingReport`: the duplicate loses no data, and a Finalize holds the parent lock so no two writers race for one sequence number.
- Fork `code-affected-set` F2, `loomRecordsDirs` in `internal/loomcli/driftwiring.go` lacking the kept directory: the fork could not show that the drift capture compares records paths, so the finding rests on an unverified reach.
- Fork `code-tests` F1, a unit row duplicating a tier-1 row: the unit row asserts the landing record's kept tip and the commit time the tier-1 row does not, so it covers more than the tier-1 row.
