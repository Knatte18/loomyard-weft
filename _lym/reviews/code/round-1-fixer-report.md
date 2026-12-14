---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: disputed
    ground: premise false
    rebuttal: "The case the finding names does not occur, which answers its unverified fact: a standalone run does not take a subdirectory of a checkout as its worktree root. The standalone target is lifted to the root of the repository it sits in before any geometry is built from it, and both production callers of NewDetachedRunner pass that lifted target. The one unlifted case is a directory below a GIT_CEILING_DIRECTORIES entry, which the operator has set so that no checkout is found above it."
    evidence:
      - internal/cliwire/standalone.go:201
      - internal/cliwire/paths.go:117
      - internal/standalonegeom/reedgeom.go:46
      - internal/burlercli/wiring.go:208
      - internal/webstercli/wiring.go:347
---

## Changes

Commits, after merging `main` (`5cd756874`):

- `fa9961975` (F1): tenter bumped to v0.6.0, which this machine's module proxy serves.
  `internal/tenting/agentpolicy/grants.yaml` drops `git-objects`, `git-refs` and `git-logs`, with the header and comments rewritten.
  Two tier-1 tests added: `TestAgentPolicy_GrantsNoWriteOnTheCodeStore` and `TestAgentPolicy_ATaskSessionWritesItsIndexAndNoRefOfTheCodeStore`.
  The first also refuses a write grant on the common dir itself, which would reach all three directories.
  The second writes the index with `git rm --cached`, since `git add` of new content would write the read-only object store.
- `3397b0349` (F2, F3, F5):
  - F2: the Held by line of The grants names the new tests.
  - F3: a failed check start in the prime returns tenter's error with the prime's way forward and no approval line; new `TestTentReach` row.
  - F5: `OutdatedAgentPolicyWayForward` names no hub file when `ConfigDir` is empty.
    `TestTentReach`'s expected text follows, and the hub form's assertion moved to `TestConfinement_OutdatedAgentPolicyWayForward`.
- `b6fec85a8` (self-check): the sibling statements in `docs/overview.md`, `internal/shuttleengine/doc.go` and `PATTERN-tent-git-writes`, and the comment F3 added.

A hub whose approved policy predates this change now has its tented starts in linked worktrees refused until the shipped policy is copied into `_tenter/` and approved.

Red checks, each with the code broken and then restored to an empty `git diff`:

- `TestAgentPolicy_GrantsNoWriteOnTheCodeStore`: with `git-refs` and `git-logs` write grants and a write access on `git-shim-dir`, it reported all three.
- `TestAgentPolicy_ATaskSessionWritesItsIndexAndNoRefOfTheCodeStore`: run with `--host local`, since the farm host lacks Landlock and skips it.
  With the refs and logs grants in place of `git-dir`, `update-ref` succeeded, the branch existed, and `git rm --cached` failed on a read-only `index.lock`.
- `TestTentReach/ALaunchInThePrimeThatTenterRefusesNamesThePrime`: with the new branch disabled, the error named the approval.
- `TestConfinement_OutdatedAgentPolicyWayForward/OutsideAHubItNamesNoHubFile`: with the condition disabled, the message named the hub's file.

## Self-check

- fix-code-correctness, MEDIUM, the F3 comment is false without Landlock and the error drops the approval: fixed differently.
  The comment is reworded.
  The message is unchanged, since both ways forward it names work on every host and the review asked for no approval line there.
- fix-code-consistency, LOW, `docs/overview.md` names the approval for every refused start: fixed.
- fix-code-consistency, LOW, `internal/shuttleengine/doc.go` omits the failed check in the prime: fixed.
- fix-proposal, LOW, the F3 comment is false without Landlock: duplicate of the first line, fixed differently.
- fix-proposal, LOW, two statements say the refusal names the copy into `_tenter/`: fixed.

## Disputed

- F6, `premise false`: see the frontmatter.

## Deferred

Nothing deferred.

## Rulings

None reached this round.
