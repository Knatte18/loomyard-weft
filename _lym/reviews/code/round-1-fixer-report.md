---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "Kept the one-git-show read, which is the fallback the fix names: with the per-record loop restored, the tools/retro test ran 17 processes, past the 16.8 its cost baseline of 14 allows. The change description now states that reason and figure."
---

# Round 1 fixer report

## Changes

- F1: `docs/research/retro/retro-20261223-153109/report.md` and `docs/research/README.md` name the slug `retro-reads-every-account` in the study's outcome (`be30dd434`).
- F2: the `tools/retro` commit carries the `Root-Cause:` trailer (`24ae15978`).
- F3: `tools/retro/figures.jq` adds one unknown cost per main session with no usage record, and the header of `tools/retro/retro.sh` says so (`24ae15978`).
  No test was added or changed, so nothing was red-checked.
- F4: `contracts/stencils/retro/retro-template-task.md` says to read the most recently written copy of a transcript (`f6fd5a712`).
- F5 (fixed differently): the loop was restored, the gate failed on cost, and the rewrite was put back.
  `_lym/landing/summary.md` states the reason and the figure.

`lym gate test --guards --tier 1 ./tools/retro` passed on the final tree before the commits.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

## Deferred

## Handed to the parent

## Rulings
