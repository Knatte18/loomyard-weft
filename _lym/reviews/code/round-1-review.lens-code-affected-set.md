```yaml
lens: code-affected-set
outcome: reported
```

The README's index of research reports doesn't list the new report; that is the one finding from the code-affected-set lens.

**Per change, the set found:**
- **The new report, `docs/research/gate/septim-farm-tmux-tier-2026-12-02.md` (added by `90f849f9c` and `41b8489fd`):**
  - **`docs/research/README.md`, the index of research reports: not covered.** Every report in `docs/research/gate/` has an entry at lines 120–123, including the trial report this one follows up. The diff adds no entry for the new report.
  - **`docs/research/gate/septim-farm-trial-2026-12-02.md:132`, which says "The cause is not isolated": covered, no change needed.** The README says a report is not rewritten when the code changes, and the new report cites the trial report itself.
  - **Code symbols the report cites (`runRequest`, `runSettings`, `farmEnv`, `createRunUser`, the reed format constants, `TestRunnerMode`): covered, no change needed.** The diff changes none of them, so nothing that reads them goes stale.
  - **PATTERN.md and `pattern/` files: covered, nothing to land.** The diff only adds a doc, so no entry governs it, and the directive declares no PATTERN changes.
  - **Stencils: none touched.**
  - **Commit messages and departures: covered.** Neither commit carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed: the change is a doc, and the record says no bug is fixed.

**Findings:**
1. MEDIUM, consistency, `docs/research/README.md:120-123`: the "gate" section lists every report in `docs/research/gate/` except the new `septim-farm-tmux-tier-2026-12-02.md`, which the diff adds without an index entry. Evidence: `docs/research/README.md:120-123` (the four gate entries), checked against the `ls docs/research/gate/` listing.

I created no throwaway repositories.

**Tool calls:**
1. `ls` of `docs/research` and its `gate` folder, plus greps for docs that reference the gate reports: to find indexes or rule documents that list research reports, which my context lacked.
2. `cat` of the start of `docs/research/README.md` and a grep for "septim" in it: to read the index's rules and its gate section, which my context lacked.
