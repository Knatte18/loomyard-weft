---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/lymtemp/sweep_test.go:311
    summary: The new TestSweep rows fill the removeDenied seam with a hand-written remover that stands in for cleanupcli's removeSubordinateTree, which PATTERN-test-stand-ins forbids, and no test drives the sweep with the real remover.
    fix: "Delete the three-row loop at internal/lymtemp/sweep_test.go:311-356. In its place add one Linux test to internal/cleanupcli/subordinatetree_linux_test.go (package cleanupcli), or extend TestRemoveSubordinateTreeRemovesATreeTheUserCannot into it, that drives sweepUserTemp end to end. Steps: t.Setenv(\"TMPDIR\", t.TempDir()), with a comment that the test is not parallel because it sets TMPDIR (lymtemp.ProcessRoot reads os.TempDir, so the root becomes <TMPDIR>/lym-<uid>, created 0700 by the user, and never the shared /tmp root). Run lymtemp.ProcessRoot once to create the root and take root.Path(). Build <root>/rdead/stores/neve owned by mapped id 1 with mode 0700 through the same unshare script the test already uses. Register the unshare rm -rf cleanup of <root>/rdead before running that script. Set the mtime of <root>/rdead with os.Chtimes to more than ten minutes ago; it holds no lock file, so the sweep judges it dead. Call sweepUserTemp(t.Context(), true) and assert that the report's Candidates equals [<root>/rdead], that Failures is empty, and that os.Lstat(<root>/rdead) gives fs.ErrNotExist. Keep the skip for a host that maps no subordinate id. Unverified: that the test fails once the denied branch at internal/lymtemp/sweep.go:131 is removed. Run it with that branch removed to see it fail."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: "The change description calls the door two-way, but the diff makes lym cleanup --apply delete data it could not delete before: dead runs' trees owned by a subordinate id, removed as a user namespace's root. A revert does not bring that data back."
    fix: "In _lym/landing/summary.md, under ## Merge danger, replace the line `**Door:** two-way` with `**Door:** one-way`. Leave the line `**Blast radius:** cleanup` as it is."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/cleanupcli/subordinatetree_other.go:13
    summary: Off Linux, every permission-denied removal now goes to a remover that always fails with errors.ErrUnsupported. On Windows, for example a file another process holds open, the reported failure gains a misleading "unsupported operation" next to the plain denial.
    fix: "Let the platform files decide whether a remover exists. In subordinatetree_linux.go, replace removeSubordinateTree's role at the call site with `func subordinateTreeRemover(ctx context.Context) func(string) error` that returns the closure calling removeSubordinateTree(ctx, path). In subordinatetree_other.go, replace removeSubordinateTree with a subordinateTreeRemover that returns nil. In internal/cleanupcli/segments.go:84-86, call `root.SweepRemovingDenied(apply, subordinateTreeRemover(ctx))`. A nil remover leaves removeDenied nil, and removeRunDirectory at internal/lymtemp/sweep.go:131 then reports the denial as before. Update the doc comments of both platform files and of sweepUserTemp to match."
  - id: F4
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/cleanupcli/subordinatetree_linux_test.go:23
    summary: The test registers its namespace cleanup only after the setup script succeeds, so a script that fails after its chown skips the test and leaves behind the subordinate-id tree this change exists to remove.
    fix: "In internal/cleanupcli/subordinatetree_linux_test.go, move the t.Cleanup block (lines 28-30) above the execkit.Command call at line 23, so it is registered right after `tree` is computed and still after t.TempDir. Its rm -rf is harmless when the script created nothing."
---

### [BLOCKING] The sweep tests replace cleanupcli's remover with a hand-written stand-in

**Location:** `internal/lymtemp/sweep_test.go:311`

**Issue:** In production only `cleanupcli`, through `sweepUserTemp` (`internal/cleanupcli/segments.go:84-86`), fills the `removeDenied` seam that `Root.SweepRemovingDenied` takes.
The new rows fill it with `os.RemoveAll` or with `errors.New("no subordinate ids")`.
PATTERN-test-stand-ins says: "An interface the module under test declares does not make its fake the module's own: when another module fills the seam in production, the fake simulates that module."
None of the exceptions fit. More than one module would have to fill the seam, and the sweep reads the remover's error, so it is no value only passed on.
As a result the namespace removal and the sweep are each tested alone, and nothing tests them together.
Every constraint violation is BLOCKING.

### [MEDIUM] Merge danger calls a door two-way while the diff deletes data

**Location:** `_lym/landing/summary.md#Merge danger`

**Issue:** The rubric makes a `two-way` call a finding when the diff deletes data.
After this diff, `lym cleanup --apply` removes trees owned by a subordinate id inside dead run and session directories (`internal/lymtemp/sweep.go:131-136`, `internal/cleanupcli/subordinatetree_linux.go:23`).
It removes them with a namespace root's privileges over every mapped id.
A revert does not restore what was removed.

### [LOW] The non-Linux remover turns every denial into "unsupported"

**Location:** `internal/cleanupcli/subordinatetree_other.go:13`

**Issue:** `removeRunDirectory` hands every `fs.ErrPermission` to the remover (`internal/lymtemp/sweep.go:131`).
Off Linux the remover always returns `errors.ErrUnsupported`, and the report then joins that to the denial.
The denial itself was already reported before this change; the only thing added is the misleading "unsupported operation".

### [NIT] The namespace cleanup is registered after the setup that needs it

**Location:** `internal/cleanupcli/subordinatetree_linux_test.go:23`

**Issue:** `t.Skipf` at line 25 runs before `t.Cleanup` at lines 28-30.
A script that fails after `chown -R 1:1` leaves an unremovable tree under `t.TempDir`.
That tree fails the TempDir cleanup and stays in the run directory.

## Rejected

- The mapping flags `--map-auto --map-root-user` repeated as literals (code-affected-set, LOW): PATTERN-code-conventions' named-constant rule covers a name or path that can go stale, not command flags.
- The error text ending in `": "` when `unshare` prints nothing (code-correctness, NIT): cosmetic, and the wrapped error still names the cause.
- Goal point G2, that cleanup tests never depend on the shared temp root: already true at the review base through `sweepNoTemp`, as code-scope found. No finding.

Focus verdicts: the removal uses the same `unshare --map-auto --map-root-user` mapping as the farm tests' own cleanups.
It fails safe, reporting the failure and deleting nothing, when `unshare` or the subordinate ids are missing, and when the platform is not Linux.
Only a candidate the sweep already judged dead reaches the remover, and that candidate is a direct child of the user's temp root.
The removal never touches a live run's tree.
The diff lands the sweep option coherently, and both `doc.go` paragraphs match the code.
