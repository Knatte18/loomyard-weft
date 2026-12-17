# Measure the whole brokered commit step by step

`gitshim-faster-c-followup-2ceaf8` · Task · research, git · draft

Depends on: [`gitshim-faster-commit`](design-gitshim-faster-commit.md), [`tenting-shim-only`](design-tenting-shim-only.md), [`tenting-git-policy-missing`](design-tenting-git-policy-missing.md), [`tenting-approved-policy-refused`](design-tenting-approved-policy-refused.md)

Measure the whole brokered `git commit -m` of one changed file, split step by step, so the next cut targets the largest remaining step.

## Background

The board entry for making a commit through the git shim fast asked to measure where the time goes step by step, with the hooks apart from the broker.
The change that started tenter once in place of three times measured only the host side (393.7 ms before, 140.2 ms after, on Neve).
The arbiter of that run left the whole-commit measurement outside it.

## What to measure

At the current tip, under one setup, time each of these for one brokered `git commit -m` of one changed file:

- the shim's steps inside the tent, its rev-parse and git config lookups;
- the repository's commit hooks;
- the socket round trip;
- the broker's placement reads: tmux pane listing, git worktree list, identity records and config reads;
- the host part, the tenter start included.

## Caps and who runs it

- The writer runs every timing from its own pane, inside its tent, in the task's own worktree.
- One input: a commit of one changed text file in the task's worktree, on the machine the run is on.
- 10 repeats of the whole commit, plus 3 warm-up commits that are not counted.
- No model calls are part of the measurement.
- The writer keeps scratch files under the worktree's `.scratch/`, and keeps every other rule and shell guard.

## Report

A report under `docs/research/` with a table of each step's median and spread over the 10 repeats, the largest step named, and one proposal for cutting it.
The run changes no code.
