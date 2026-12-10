```yaml
lens: fix-proposal
outcome: reported
```

Lens fix-proposal: I challenged the proposals the fixer carried out as written (F1, F2, F4, F5).

**1. [LOW] F2's revert leaves F1's outcome text and the summary claiming more of rank 4 than now ships.**

Changed text:
- `docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md:9-10` and its twin at `docs/research/README.md:473`: "its non-farm flows wait out shorter injected times (ranks 1 and 4, `ts-gatecli-task-gate`)".
- `_lym/landing/summary.md`: the title "shorter injected waits" and the line "The study's preamble and index entry now say ranks 1 and 4 are built".

Evidence:
- The report's rank 4 row (line 509) is "`internal/gatecli`: shorter injected waits in the non-farm flows | up to 3 s".
- Commit `d0078f42f` shortened two waits: the join cap and the timeout row's unit, 3 s to 1 s.
  The `TestRunBuild` change lengthened units and does not count.
- F2 restores the timeout row's 3 s. The before figures were 3.10 and 3.46 s and the after figures 1.34 and 1.19 s, so most of rank 4's measured saving goes with it.
- The only shortened wait left is the computed join cap. The summary says it "saved nothing measurable" (4.68 and 4.76 s before, 4.86 and 5.14 s after).

F2 left these sibling texts unchanged, so a reader of the outcome sees rank 4 as built when only the join cap remains.
A fix would say rank 4 is partly built (the join cap only, with the timeout row's unit kept for the stand-in's start), or drop "and 4" from both texts.

F1, F4 and F5 hold as proposed:
- **F1:** a slug in backticks matches the other `acted-on` entries, such as `ts-gatecli-nonfarm`.
- **F4:** the new comment states the condition `requireLive` discriminates on.
- **F5:** a search of every file in the worktree finds no link to the old heading or its anchor.

Throwaway repositories created: none.

Tool calls:
- `git show d0078f42f`: which waits the shorten-waits commit changed. My context held only the review's account of it.
- A grep of the whole worktree, every extension, for the old heading and its anchor. The review's grep covered only `.md` and `.go`.
- A grep of the report for its rank table: the wording of rank 4. My context held only the report's first 20 lines.
