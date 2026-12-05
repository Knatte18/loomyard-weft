---
round: 2
focus:
  - "In docs/research/platform/landlock-trials-2026-12.md, around the `detach-client -E` passage (near lines 127 and 133) and its row in the design table (near line 250): does the text claim only what `runReport` in docs/research/platform/landlock-trials/tmux-domain/main.go measures, namely that the command runs restricted, and not which Landlock domain it runs in? The same claim in _lym/landing/summary.md (near line 35) must match."
  - "In docs/research/platform/landlock-trials-2026-12.md, the design-table row about a rule on a missing path (near line 257): does it state only what the trial's `newRuleset` O_PATH open shows, and leave open whether the area's ruleset builder fails loud or skips the path?"
  - "In docs/research/platform/landlock-trials-2026-12.md near line 26 and _lym/landing/summary.md near line 27: does the list of what differs between the two runs name every kind of difference present in the recorded data files under docs/research/platform/landlock-trials/data/ (pids, thread counts, paths, commit hashes, times)?"
  - "In _lym/landing/summary.md near line 7 and docs/research/platform/landlock-trials-2026-12.md near line 17: does the 'no lym code changed' wording match the diff, which edits two lym test files, internal/lymcwd/enforcement_test.go and internal/fslink/linkcalls_enforcement_test.go?"
  - "In docs/research/platform/landlock-trials/run.sh near lines 18-19: does the repository root come from the script's own directory, as its header says, and not from the current directory?"
  - "In docs/research/platform/landlock-trials-2026-12.md near line 151 and near lines 231-232: does each claim about the grants `go` and `git` needed, and about the ABI 11 bits refused, stay within what `runDomain` in toolchain/main.go grants and what `rights-beyond-abi-9` in the failure-modes program tried?"
  - "In docs/research/README.md near line 313: does the index link text 'seven standalone programs' point at the programs' directory?"
---

Round 2 re-checks the claims the first round found wider than their measurements, and the fixes that narrow them.
