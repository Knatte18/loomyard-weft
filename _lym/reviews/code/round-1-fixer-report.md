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
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed-differently
    reason: "No reconcile can show the adapter: shed maps the run id self to the worktree's own run directory (internal/shedrun/paths.go, RunDir and runSegment), so a status written for self is read as that run. Asserted the installed adapter directly through runRecordPaths and an export_test accessor instead."
  - id: F12
    disposition: fixed-differently
    reason: "The proposed limit to the push, the origin reads and the reconcile is also false: the takeover read in a rejected records push, OriginParentRunStatus, OriginBattenStatus and the replay's Finalize check use shedrun or shedengine directly. The sentence names what the seams supply and those reads."
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
---

# Fixer report, round 1

All fifteen findings are fixed.
`lym gate test --tier 0 --tier 1` passes on the changed packages, `internal/testkit/...`, `cmd/lym` and `internal/lymcwd`.

## Gate repair

The round's gate found three comments wrapped mid-sentence:
in `internal/boardengine/originreconcile_integration_test.go` (`addPublishedPair`),
`internal/fabricengine/doc.go` (`# Required seams`)
and `internal/fabricengine/pushclasses_integration_test.go` (`TestPushFailureClasses`).
Each is rewritten as one sentence per line, and the seam setters' sentences now precede the exceptions.
The change is comments only, in its own commit.
Both tiers pass again on `internal/fabricengine` and `internal/boardengine`.

## Changes

- **F1** — `PushBoardFacts.DiscardWorkFlag` is filled from `DiscardWorkFlag`; the tracking-ref delete carries no `Ref`, and `ActionRefDelete`'s comment says so.
- **F2** — `fabrickit.EntryOf` and `fabrickit.BranchOf` added.
  The boardengine tests declare the entry builder, hub builder, board publish, reconcile and lookups once.
  fabricengine's `entryOf`, `requireEntry` and `kindCount` had no caller and are deleted; `branchOf` uses the kit.
- **F3** — the absent-pair rows use `teardownRecorder` over the real seams and fail on any call.
- **F4** — `ownerOf` reads parents through `hubgeom.ParentOf`.
  The unverified fact reads true: `AddOptions.Parent` names the pair a new pair forks from, passed through `hubforge.AddPairWith`.
- **F5** — fabric's test lines over the range stand at +2171 -2502 (net -331), from net +186.
  The commit message of `b57d0d3af` lists each cut with its holder.
  Two cuts I had made were restored before the commit, since each guarded a branch alone:
  `NotPostedLeavesNotifiedUnsetSoTheNextFailureMails` and `OwedUnrecorded_ADivergedCodeBranchWritesItsRecord`.
- **F6** — holders added for the rewritten reflog read, the move record, the teardown error and both ancestry reads.
  The unverified state is an uncommitted file in the pair's code worktree: the removal returns `worktree has uncommitted changes; use --force`, with no busy flag.
- **F7** — three rows in the stop table.
- **F8** — the unreachable-origin rows trace each wait.
- **F9** — the engine's two parse errors name the status path, tip and repository.
  `pairteardown`'s names the run-relative tree path and says it sits under the records branch's anchor, which that package does not hold.
- **F10** — four rows in `TestPushSide`.
- **F11** — see the frontmatter.
- **F12** — see the frontmatter.
- **F13** — the field list and the core's rule summary are completed.
- **F14** — the six unread fields and their assignments are gone.
- **F15** — the two warnings are back, each with its attempt number.

Observed while fixing F11, outside this round's findings and unchanged by it:
a hub-scope reconcile lists the prime's own run directory, named after the prime worktree, as a candidate run, and `Reserved` does not filter that name.

## Self-check

All four lenses reported.

- fix-consistency, MEDIUM, `# Required seams` sentence still false: fixed.
- fix-consistency, LOW, `ActionRefDelete` comment stale: fixed.
- fix-consistency, LOW, `TestPushFailureClasses` doc comment overstates its rows: fixed.
- fix-code-correctness, MEDIUM, the F11 assertion passes with `Reserved` broken in a full package run: fixed-differently.
  The lens's undecodable-status option also fails with the adapter intact, since the file is the worktree's own run record; the adapter is asserted directly.
- fix-code-correctness, LOW, `childOnOrigin` prints the path without the anchor: fixed.
- fix-affected-set, MEDIUM, `# Required seams` sentence false for the push: fixed.
- fix-proposal, MEDIUM, the F11 assertion passes with `Reserved` broken: fixed-differently, as the fix-code-correctness line.
- fix-proposal, MEDIUM, `# Required seams` sentence still false: fixed.
- fix-proposal, LOW, `ActionRefDelete` comment stale: fixed.
- fix-proposal, LOW, `childOnOrigin` path wrong in an anchored hub: fixed.

## Disputed

## Deferred

## Rulings
