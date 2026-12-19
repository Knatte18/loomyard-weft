---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The after figures are in the change description, but under `## What changes` rather than `## To check by hand`, since a finished measurement leaves nothing to check by hand. Tier 2 was also run for boardengine, battencli and landingshed, because `lym gate report` holds their 4,090, 5,464 and 2,193 baselines in tier 2 rows."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "No change of the diff alters when a seed pass commits or starts a pusher, so the description takes the proposed second branch, worded as an inference from the diff (the test could leave a pusher running before), since no run of the earlier tree observed it."
  - id: F7
    disposition: fixed-differently
    reason: "The blast radius is `git`, not `fabric`: a wrong gitrepo answer also breaks board sync, the owner-set write and the pushers, which do not go through fabric, and `git` covers those and the fabric store config write."
---

## Changes

- F1: `_lym/landing/summary.md` gives git calls per package before and after, and drops the bullet saying no run was made.
  The runs were over the tree holding the F2 to F5 commits.
  `lym gate test` over boardengine, loomcli, battencli and landingshed passed at `--tier 1`; loomcli passed at `--tier 2`, as did the other three.

  | Package | Tier 1 after | Tier 2 after |
  | --- | --- | --- |
  | boardengine | 3,259 | 3,259 |
  | loomcli | 5,446 | 6,283 |
  | battencli | 4,318 | 4,318 |
  | landingshed | 1,535 | 1,535 |

- F2: `pattern/PATTERN-test-isolation.md` says a copy writes its folded board commit to the ref in origin (commit 1a91595d9).
- F3: `StageAndCommit`'s doc no longer names a repository pre-commit hook (commit d431deb32).
- F4: `fetchesInOneRun` answers false when `fetch.all` is on; the file header, both doc comments, `internal/gitrepo/doc.go` and the change description name it (commit 13b7ffac7).
  `TestFetch_RemoteAdvanced_UpdatesTrackingRefWithoutMovingHEAD` now adds a second remote with `fetch.all` on.
  Red check: with the `fetch.all` condition removed it failed at tier 1 with `ref not found: refs/remotes/second/main`.
- F5: `initQuietBare` uses `autoGCOffSettings` (commit 82bc47326).
- F6, F7: change description only.

`lym gate test --guards ./internal/gitrepo ./internal/fabricengine` passed. A comment in `pull.go` was rewrapped after that run to clear `lym loom lint-comments`, which then passed.
`lym loom validate-description` passed after the last description edit.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal, MEDIUM, F7's `fabric` names less than before: fixed with an own change, `git`.
- fix-proposal, MEDIUM, F6's sentence said the change does not touch the pusher, though the pusher calls rewritten reads: fixed as proposed.
- fix-proposal, LOW, F1's table sat under `## To check by hand`: fixed as proposed, moved to `## What changes`.

## Disputed

## Deferred

## Handed to the parent

## Rulings
