---
dispositions:
  - id: F2
    disposition: fixed-differently
    reason: "The premise holds. Instead of guarding the second check inside one shared reader and setting `AheadRead` true for a check that did not run, each field has its own reader, so `ParentTipsRule`, which already asks for Ahead only when the tip is not behind, decides. The change description sentence names ahead as well as diverged tips, since both can start two `git merge-base` processes."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The proposed sentence failed `lym loom lint-comments` as one long line, so it is written as several sentences. The proposed list also missed two cases where git answers: a pathspec on a handle off a checkout root, and a per-worktree ref."
---

## Changes

- F2: `internal/fabricengine/parenttips.go`, `runParentTips` reads `Behind` and `Ahead` through separate readers, with the comment above them updated.
  The change description says how many checks each tip takes and what a long history costs.
- F3: the change description's kept-answers bullet says every `MergeTree` caller in the process reads kept answers,
  webster's parent-merge check among them.
- F4: the fact the fix left unverified is settled.
  `Fabric.MergeBase` (`internal/fabricengine/warpforward.go`) takes the base from `HEAD`, which Finalize's parent merge moves,
  so a per-Finalize keep would be wrong.
  The fix's own alternative applies: the change description's merge-base bullet now says it is read at each step, in process, and why it is not kept.
- F5: `internal/gitrepo/doc.go` names every case of the changed-path read that git answers.

Commits: `72263f640` (F2, with F3 and F4, whose changes are in the change description alone), `ff7264513` and `6eefa97a9` (F5).

No test was added or changed, so there was nothing to red-check.
The `--guards` gate passed for `internal/fabricengine`, `internal/gitrepo` and `internal/landingshed` through tier2,
and for `internal/gitrepo` again before the last commit.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, the change description's `ChangedPaths` bullet left out short branch names: fixed.
- fix-code-consistency, LOW, `doc.go` left out the pathspec on a handle off a checkout root: fixed (merged with fix-proposal's second finding).
- fix-proposal, LOW, the long-history bullet named only diverged tips: fixed.
- fix-proposal, LOW, `doc.go` left out the off-root pathspec and per-worktree refs: fixed.

## Disputed

## Deferred

## Handed to the parent

## Rulings
