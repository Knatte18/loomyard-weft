```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens, covering what the diff's changes force outside the lines it touches.

**Per change, the affected set and whether it is covered**

1. `tempSweep` signature gains `ctx` (`internal/cleanupcli/segments.go:72`).
   - Callers and implementers: `sweepUserTemp` (segments.go:79), the `sweepTemp(ctx, apply)` call in `segmentsOver` (segments.go:178), `Command` and `commandSweepingTemp` (cli.go:19, 23, 113) and `sweepNoTemp` (cleanup_integration_test.go:63).
   - Tests that use it: cleanup_integration_test.go:174 and 457, cli_test.go:65.
   - All covered: every one passes or declares the new shape.
2. `sweepUserTemp` now calls `Root.SweepRemovingDenied` with the `unshare` remover.
   - The doc of its only production caller, the temp segment in `internal/cleanupcli/doc.go:55-60`, is updated.
   - The temp-sweep line in `docs/overview.md:1106` and the `internal/lymtemp/` line in the tree at `docs/overview.md:441` stay true at their level of detail. Covered.
3. New `Root.SweepRemovingDenied` and the `removeDenied` field (`internal/lymtemp/sweep.go:109`, `root.go:24`), plus the denied branch in `removeRunDirectory` (sweep.go:131).
   - `removeSessionDirectory` reaches the branch too (session.go:144-149). Session directories get the fallback as well, and nothing in the docs contradicts that.
   - The start-of-process sweep calls `Sweep` with `removeDenied` nil, so its behaviour is unchanged.
   - `internal/lymtemp/doc.go` is updated.
   - Rule docs: the `Root.Sweep` bullets in the PATTERN-lym-files background (never reads inside a live run directory, never touches an unprefixed entry or a link) stay true, because only a candidate already judged dead reaches the remover. Nothing there needs changing.
   - PATTERN-leaf-packages `internal/lymtemp` (stdlib and `oslock` only): the import set is unchanged. Covered.
   - PATTERN-test-stand-ins: **not covered**, see finding 1.
4. New `removeSubordinateTree`, Linux and other platforms (`subordinatetree_linux.go`, `subordinatetree_other.go`).
   - PATTERN-child-processes: the spawn is logged at Info and so is the teardown (subordinatetree_linux.go:24, 26). The child is waited on through `CombinedOutput`. It is short-lived and not a run's process, so the runproc registration rule does not apply. Covered.
   - PATTERN-code-conventions, named constants: the program name is `unshareProgram`. The mapping flags `--map-auto --map-root-user` are repeated as literals in production (linux.go:23) and twice in the test (linux_test.go:23, 29). See finding 2.
5. Commit message (207be13): there is no `Pattern-Departure:` trailer and none is needed. The `Root-Cause:` trailer names the defect the diff removes, a removal done only with the user's own permissions. No PATTERN changes are declared and the diff edits no `PATTERN.md`. No stencil is touched. Covered.

**Findings**

1. **BLOCKING** · design · `internal/lymtemp/sweep_test.go:329`
   - The new rows fill the `removeDenied` seam with a hand-written remover: `os.RemoveAll`, or `errors.New("no subordinate ids")`. In production that seam is filled only by another module, cleanupcli's `removeSubordinateTree`.
   - PATTERN-test-stand-ins says that when another module fills a seam the module under test declares, the fake simulates that module. None of its exceptions apply: only one module fills the seam, and the code under test interprets the remover's error.
   - Evidence: the test-stand-ins background, "An interface the module under test declares does not make its fake the module's own…", and segments.go:84-86.
   - Fix: drive the handoff with the real remover, in the module that owns it, or record why the rule does not reach this seam.
2. **LOW** · consistency · `internal/cleanupcli/subordinatetree_linux.go:23`
   - The namespace mapping flags `"--map-auto", "--map-root-user"`, which the test must mirror to build the same case, are repeated as literals at linux.go:23 and linux_test.go:23 and 29 rather than declared once beside `unshareProgram`.
   - This is a weak fit for the named-constant rule in PATTERN-code-conventions, since these are flags rather than names or paths. Raised for the handler to judge.

Tool calls:
1. A grep of docs/, pattern/, PATTERN.md, the doc.go files and cmd/ for descriptions of the temp sweep and for `unshare`. My context lacked the doc and rule readers of the changed behaviour.
2. A grep of `docs/overview.md`, `PATTERN.md` and the doc.go hits for their exact lines. I needed to check whether each was left wrong.

No throwaway repositories created.
