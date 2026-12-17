# Measure the whole brokered commit step by step

`gitshim-faster-c-followup-2ceaf8` · Task · enhancement, git · draft

Depends on: [`gitshim-faster-commit`](design-gitshim-faster-commit.md), [`tenting-shim-only`](design-tenting-shim-only.md), [`tenting-git-policy-missing`](design-tenting-git-policy-missing.md), [`tenting-approved-policy-refused`](design-tenting-approved-policy-refused.md)

The board entry for making a commit through the git shim fast asked to measure where the time goes step by step, with the hooks apart from the broker.
The change that started tenter once in place of three times measured only the host side (393.7 ms before, 140.2 ms after, on Neve).
Still unmeasured: the whole brokered `git commit -m` of one changed file, split into the shim's steps inside the tent (its rev-parse and git config lookups), the repository's commit hooks, the socket round trip, the broker's placement reads (tmux pane listing, git worktree list, identity records, config reads) and the host part.
Take that measurement at the current tip under one setup, so the next cut targets the largest remaining step. The one tenter start, at about 140 ms, is likely the largest of them.

The arbiter of run gitshim-faster-commit left this work outside the run when it ruled finding F2 of round 1 at Code-Bouncer: Accept that the Figures table covers the host's part of the commit alone. The diff changes only that part, so the whole commit's before/after delta equals the host delta, and the change description says plainly what it leaves out.
