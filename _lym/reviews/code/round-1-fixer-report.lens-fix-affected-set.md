```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the F1 gate-site list and the F2 comment fix cover every member of their sets.

**Findings**

- LOW (F1, `_lym/landing/summary.md`, the section "Where a gate runs, and whether its tree can equal one already gated"). The fixer's added bullets cover Webster's `final`/`round` gates and Harden-Burler-Fix, but the list still omits sites that `pattern/PATTERN-gate-slot.md` names as verify sites.
  - Evidence, from `pattern/PATTERN-gate-slot.md`:
    - Line 106 names `lym webster verify` and the Drift-Verify gate.
    - Lines 108-110 name the Darn-Write red-first gate.
    - Line 129 names PR-Review's `pr-review` key.
  - Which of these belong in the list is a judgement call. Drift-Verify and PR-Review may lie outside "darn, jacquard and a beam's landing", and the review did not name them. The red-first gate is in darn, and `lym webster verify` is in jacquard. The review's own prose says the red-first .NET checkout passes `--no-carry`, so the summary should state it never carries, the same as Harden-Burler-Fix.
  - The "Webster's end gate" bullet says "(`final`)", which also covers `lym webster verify`, but the summary does not say so.

- F2: no findings. The grep over `internal/**/*.go` for "worktree's green record" and "worktree green record" returns nothing, so no twin of the stale comment remains.

**Throwaway repositories created:** none.

**Tool calls**
1. `grep` for "worktree's green record" in `internal/*.go`: to find twin stale comments for F2. My context lacked that search.
2. `grep` for gate key literals in `internal/*.go`, plus `grep` for gate-key mentions in `PATTERN-gate-slot.md`: to enumerate the gate-site set for F1. The grep matches were mostly noise.
3. `Read` of `PATTERN-gate-slot.md` lines 90-129: to see the full site list that the review cites at lines 96-117. My context held only the review's description of it.
