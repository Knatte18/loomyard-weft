```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each hunk of the diff to the goal points of the board entry.

**Decisions (decision record alone; the record has no `Added after Discussion` entries)**
- G1, from `## Goal`, Idea: `internal/planparser` counts a card target that is an extensionless file for its parent directory, as it does for a file with an extension. The `## Seen` symptom is the card verify gate listing such files as Go packages.
- The record names commit 2c34bc1ec as a possible starting point. That is a pointer, not a separate decision.

**Changes → decision**
- C1: `internal/planparser/targetdirs.go` `CardPackages`. It adds a disk check that remaps an existing file target to `path.Dir` with `namesGo=false`. It also adds the `isFile` helper and uses the remapped `dir` for the module, package and removed lookups. Traces to G1, the symptom path that `gatecli/scope.go:934` `cardPackages` feeds to the verify gate.
- C2: `targetdirs.go:96`, a new doc-comment line on `CardPackages`. Forced by C1.
- C3: `internal/planparser/cardpackages_test.go`, two extensionless fixture files and a new table row. Forced by C1, as its test.
- The whole diff is byte-identical to the reverted starting-point commit 2c34bc1ec (checked with `git show`).

**Decision → changes**
- G1: built by C1, but only partly; see finding 1.

**Findings**

1. Severity LOW. Class `scope`. Location: `internal/planparser/targetdirs.go:35` (`CardTargetDirs`) and `:404` (`targetDir`).
   - Summary: G1 asks that `internal/planparser` count an extensionless file target for its parent directory, as it does for a file with an extension. The diff does this only inside `CardPackages`. `CardTargetDirs` still returns the file itself as a `Dir`, and `RefScope`, `RefFile` and `unitDir` still read it as a directory. Other consumers of that output still see the file as a directory:
     - `batcher/dag.go:188`: the footprint key is `dir:&lt;file&gt;`, not its parent.
     - `batcher/estimate.go:368`: `package:`/`tests:` read-set keys and `sizes.TestFiles` get the file's path.
     - `verifypackage.go:89`: `createdDirs` admits the file path as a created directory.
   - The change description at `_lym/landing/summary.md:14-15` records this narrowing as a design decision, but nothing in the record approves it. The gate failure the goal reports is fixed. The wider wording of the Idea is met only for the verify-gate path.
   - Fix: either extend the mapping to `CardTargetDirs` (it has no worktree, so this needs a disk-aware variant or a worktree parameter), or have the parent confirm that the verify-gate path alone is the scope.
   - Evidence: `_lym/discussion/decision-record.md:12`, `targetdirs.go:42-56` and `:404-419`, `batcher/dag.go:188`, `batcher/estimate.go:368-370`, `verifypackage.go:89-92`.

No unrequested scope: every hunk traces to G1 or is forced by C1.

No throwaway repositories created.

Tool calls:
1. `git show 2c34bc1ec -- internal/planparser`: the starting-point commit the goal names, to compare it with the diff. My context did not hold it.
