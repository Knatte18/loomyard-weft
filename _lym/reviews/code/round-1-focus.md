---
round: 1
focus:
  - "internal/gaterun/child_unix.go, limitCoreDumps and NewShellChild: lowering the gate process's own soft core limit as a side effect of building a command. Which processes inherit it, which callers reach NewShellChild, and is concurrent use or the failure path sound?"
  - "Coverage of the shell-kill source: which test or lym paths can end a shell with SIGSEGV or SIGABRT outside NewShellChild (other spawn paths, farm, prebuilt binaries, tmux strands, non-gate test runs), and do the dumps the board entry describes stop on all of them?"
  - "The 1-byte limit claim: does the kernel behaviour hold as stated in the comments and docs (piped core_pattern, a hard limit of 0, other core_pattern forms), and does the change description's evidence reach the changed path with figures from the current code?"
  - "internal/gatecli/tierrun_spawn_test.go: the test now sets the test process's own soft core limit while parallel. Does that hold, does each row still prove the code under test set the limit, and is the removed command-line assertion covered or declared as a loosened check?"
  - "internal/gatecli/report.go, the calls list: is each call's slug, gate key, start and summed counts right across records of one call id (several tiers, farm retries, several hosts, carried, build, abandoned, no-verdict, --since cutting through a call), and does it answer the entry's ask that a landed run's counts survive its worktree?"
  - "Do the test counts get recorded for every kind of gate call, including pytest calls and farm runs, the case the board entry names?"
  - "Docs and change description: check gatecli and gaterun doc.go, the report help text and _lym/landing/summary.md against the diff, including the merge-danger door and blast radius."
---
Seeded from the board entry's two fixes and the two commits of the review range.
