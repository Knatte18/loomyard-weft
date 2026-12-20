---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/fabricengine/warpclean.go:25
    summary: Only Preflight skips an untracked code-side .lym; every later clean and verify gate built on verifytree.DirtyPaths still counts it, so a run whose .lym exclude line is missing now passes Preflight and halts with ?? .lym at its first gate.
    fix: "Make the same untracked .lym pass the checks a run reaches after Preflight, and pin it with a row. Two ways, pick one. (a) Remove the cause: keep the anchor's .lym exclude line present whenever .lym exists. In internal/fabricengine/junction.go namesWiredInSiblingWorktrees, a sibling's .lym counts as needing its line only when fslink.IsLink reports a link, so a sibling whose .lym is still a real directory loses its line on another worktree's unwire (the cause the commit message names); count any existing entry at a never-committed structural name (fabriclayout.StructuralNeverCommittedDirs) as needing the line. (b) Exempt it where the checks read status: give verifytree.DirtyPaths (internal/verifytree/verify.go:398, which already imports internal/lymdirs) an exclude pathspec for the anchor's lymdirs.DotLymDirName. Unverified for (b): DirtyPaths takes only the worktree root, so a subpath anchor's .lym needs the anchor passed in by its callers, which were not each read. Unverified for (a): that a warp worktree's .lym can legitimately be a real directory, which only the commit message states. Add the regression as an assertion in assertCodeSideDotLymIsExempt that verifytree.DirtyPaths(h.PrimeWorktree()) returns no path with the line stripped."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/fabricengine/warpclean.go:25
    summary: The board entry asks the check to ignore .lym and the other lym-owned directories, or to name their cause in the refusal; the diff covers .lym alone, so the _lym and .scratch links and the configured pathspec junctions still refuse with the generic code-changes advice when their exclude line is missing.
    fix: "For each lym-owned link at the code side's anchor whose ignore rests on an info/exclude line (the junction names seedGitExclude writes in internal/fabricengine/junction.go:488, and the .scratch link seedScratchLinkExclude writes in internal/fabricengine/scratchlink.go:84), do one of: exempt it in Clean only while the entry is an untracked link (fslink.IsLink true), so a tracked change at that path still counts; or, when Clean's warp reason lists such a path as untracked, have internal/fabriccore CleanReason's caller replace the generic advice with a reason naming the missing exclude line and its fix, such as re-running lym fabric's wiring verb. Update the _lym/landing/summary.md design bullet that says only .lym is skipped to match. Unverified: which fabric verb re-seeds the exclude lines, since its name was not read."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/preflight/preflight_integration_test.go:467
    summary: assertCodeSideDotLymIsExempt restores the stripped exclude file only after its asserts, so a t.Fatalf in the status check or in assertCheckResolved leaves the shared fixture's exclude file stripped, against its own doc line saying it restores the file afterwards.
    fix: "Right after the os.WriteFile that writes the stripped content (line 467), register the restore with t.Cleanup(func() { if err := os.WriteFile(excludePath, original, 0o644); err != nil { t.Errorf(\"restore %s: %v\", excludePath, err) } }), and delete the trailing restore block at lines 475-477."
---

### [MEDIUM] Later gates still count the untracked `.lym`

**Location:** `internal/fabricengine/warpclean.go:25`
**Issue:** The diff exempts the anchor's `.lym` in `fabricengine.Clean`, which only Preflight's `CheckResolved` calls (`internal/preflight/preflight.go:92`).
The checks a run reaches after Preflight run a bare `git status --porcelain -z` through `verifytree.DirtyPaths` (`internal/verifytree/verify.go:398-404`): `verifytree.Verify` returns `StatusDirty` on any entry (`verify.go:465-470`), and the loom clean gate (`internal/loomshed/cleangate.go:22`), the loom verify gate (`internal/loomshed/verifygate.go:150`), the landing and sampler dirty checks (`internal/loomcli/landingdeps.go:567`, `internal/loomcli/samplerwiring.go:88`) and webster (`internal/websterengine/gitwrap.go:861`) use it too.
With the exclude line missing, the same `?? .lym/` that halted the run at Preflight now halts it at its first gate instead, still with advice to commit or remove it.
The cause the commit message names stays in place: `namesWiredInSiblingWorktrees` (`internal/fabricengine/junction.go:447-465`) keeps a name's exclude line only for a sibling whose entry is a link, so a sibling whose `.lym` is a real directory loses its line, and the issue's `?? .lym/` with a trailing slash is that directory shape.
The board entry's literal ask for Preflight is met, hence MEDIUM rather than BLOCKING.

### [MEDIUM] Other lym-owned entries are left counted

**Location:** `internal/fabricengine/warpclean.go:25`
**Issue:** The board entry's "What to do" names `.lym/` "(and the other lym-owned directories)", and asks that a setup where one can be untracked get a refusal naming that cause.
`fabriclayout.StructuralNeverCommittedDirs` is `.lym` alone (`internal/fabriclayout/structuraldirs.go:22-24`).
The `_lym` junction, the `.scratch` link and the configured pathspec junctions are ignored on the code side only through the shared `info/exclude` lines that `seedGitExclude`, `unseedGitExclude` and `unseedScratchExclude` write and strip, so the same missing-line cause dirties them with the generic advice.
The change description's reason for keeping `_lym` counted covers a tracked `_lym`, not an untracked link whose line is gone.

### [LOW] Test helper restores the exclude file only on success

**Location:** `internal/preflight/preflight_integration_test.go:467`
**Issue:** The `t.Fatalf` at line 472 and `assertCheckResolved`'s `t.Fatalf` at line 107 return before the restore at lines 475-477, and no `t.Cleanup` holds it.
In `TestHub` a failed step ends the flow, so no later step reads the stripped file, but the helper's doc claims a restore it does not guarantee.

## Rejected

- Root-Cause trailer naming a symptom: the trailer names Clean's missing pathspec, which is the defect this diff removes, and the board entry's first option asks for exactly that change; the deeper exclude-line cause is carried in F1 instead.
- Direct `os.WriteFile` into `info/exclude` in the test: other integration tests write the file the same way, and the git-dir write rule governs lym's own code, not test fixtures.
- Pathspec shape: a throwaway repository showed `:(exclude).lym` and `:(exclude)backend/.lym` hide both the directory and the link shape and stop at the segment boundary; `.lym` lives only at the anchor per `PATTERN-lym-files`.
- Merge danger: the diff changes no record or board format, no config meaning and pushes nothing, so `two-way` and `preflight` hold.
