```yaml
lens: fix-claims
outcome: reported
```

fix-claims lens: checking the count and fact claims in the new "Round 3 — per-file sizing of D1's engine target" section of `_lym/discussion/support-log.md` against the measurements at HEAD (`0e4f21e36`).

The class table and the floor and central-estimate arithmetic check out. The figures are 13,689 / 2,411 / 11,278 = 4,825 + 4,225 + 2,228; 111 files with 20,138 / 4,547 / 15,591; floor 19,698; central estimate 22,188; about 2,843 comment lines kept. The run-type list matches the receivers that own a `read` or `runners` method.

Findings:

1. LOW. Changed text: "The named moves out of the other files take it down by about 1,600: D4's parsers about 450, D5's rules about 320 …". Summary: some of the D4 and D5 lines subtracted here sit in runner files, so they are counted twice. Evidence:
   - The floor already drops every unexported helper of the runner files.
   - Some D5 rule lines being subtracted again sit in runner files:
     - `settleWeftMarker` (30 code and blank lines), `reconcileWarpBinding` (19) and `checkJunctionHealth` (12) in `reconcile.go`;
     - `siblingDirtOutsideRecords` (24) in `remove.go`.
   - Some D4 parsers sit in runner files too: `remoteBranchTips` and `remoteTagRefs` in `cleanupremotewarp.go` (about 55), and `originBranchHead` in `pushclassified.go` (about 20).
   - About 160 lines are therefore subtracted twice. The floor after the named moves is nearer 18,260 than 18,100, and the gap to 17,500 is nearer 760 than 600.
   - The conclusion only gets stronger, but the sentence's "out of the other files" is not true of those lines.

2. LOW. Changed text: "the runner files keep only their exported declarations, package and imports, 2,228". Summary: the 2,228 also counts the runner files' unexported type, var and const declarations. Evidence: the measured bucket is everything in those files outside the unexported funcs. That includes the per-verb run-type struct declarations, such as `type pullSteps struct` at `pull.go:323-341` and `type removeRun struct` at `remove.go:227`, which D3 removes. So the floor keeps some lines D3 removes. That works against the target, not for it, so the label is inaccurate but the conclusion holds.

3. LOW. Changed text: "about 825 of the 1,179 code lines of the read helper files". Summary: the 1,179 counts code and blank lines, not code lines alone. Evidence: 1,179 is the sum over those eight files of total minus comment lines, which leaves blanks in. Elsewhere the section labels such figures "code and blank lines".

No further tool calls made, and no throwaway repositories created.
