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
---

# Fixer-report, round 1

## Changes

Commits, in order: `bf0d764db` (F1, F4), `43e2de793` (F2), `f743e52c8` (F3), `cd15adc2c` (F5), `9a8b11a0a` (F6).
F7 edits the change description under `_lym`, which no commit carries.

- **F1, F4** (`internal/fabriccore/boltrealign.go`, `internal/fabricengine/boltrealign.go`, `internal/gitrepo/ancestry.go`):
  - `gitrepo.Repo.AncestorSHAs` lists every commit reachable from a tip with one `git rev-list`.
    The review left open whether such a method existed; none did (`FirstParentSHAs` lists the first-parent chain only), so it is new.
    It is pinned in `gitrepoPinnedRunBoundMethods` in `cmd/lym/gitrepoboundary_test.go`.
  - `RealignReads` gains `Ancestors`, and `GatherRealignFacts` takes the last-held tip from that one list.
    `IsAncestor` stays for the last-held tip against origin's tip.
  - The engine wires `Ancestors` to `AncestorSHAs`.
  - `LastHeldDay` and `Folded` are read only when `Head` equals `LastHeld`.
    The doc comment of `GatherRealignFacts` names the remaining cost: that head reads both whole chains on every call while the verdict keeps the diverged path.
  - Tests:
    - `TestRealignVerdict` gains a `wantFolded` column and the row `AHeadHoldingNoReflogValueKeepsTheReplay`, and its fake history supplies `ancestors`.
    - `TestAncestorSHAs_RejectsInvalidTip` (tier 0) and a `TestHistoryReads` step (tier 1) cover the new method.
- **F2** (`internal/fabricengine/broadreconcile_test.go`, `internal/fabricengine/broadrig_test.go`):
  - `TestReconcile_RepairsALocalHubAndSettlesItAgainstOrigin` gains the subtest `RealignsTheBoardOntoASquashedOriginAndReplaysItsOwnCommit`.
  - The board pushes a tip, so its tracking reflog holds an `update by push` entry, which the subtest checks.
  - Origin's board branch is then rewritten to a baseline root plus the tip's twin, and the board holds one more local commit.
  - After `ReconcileOrigin`, the board's `HEAD~1` is the twin, `HEAD` changes only `local.txt`, both files stand, and no `set-aside/*` tag exists.
  - The helper `commitTwin` in `broadrig_test.go` builds the twin with `git commit-tree`.
  - Both unverified facts held: the board's tracking ref keeps a reflog with the push entry, and the subtest adds no fixture builder call site, since it uses only local helpers and `newBroadHub`.
- **F3** (`internal/fabricengine/originreconcilemoves.go`): `readOriginEnded` counts `ahead` with `CommitsNotIn(head, base)`, from the head read there.
  `base` is `cmp.Or(RealignBase(judged[i].Realign), outcomes[i].OriginHead)`, so a realigned Bolt counts from its last-held tip and every other target from origin's head.
- **F5** (`internal/fabriccore/originjudge_test.go`): the row `ABoltBranchTheRealignVerdictMovesNeedsReplay` is deleted.
- **F6** (`internal/fabriccore/action.go`): the doc above `Before` and `Base` now names both uses of `Base`.
- **F7** (`_lym/landing/summary.md`): the no-reflog bullet now says such a Bolt reads no values and keeps the ordinary path.
  The same file now also describes `AncestorSHAs`, the narrowed fact reads, the one-list probe, the new tests and the removed `TestOriginJudge` row.
  `lym loom validate-description` answers `ok: true`.

Red-checks, each run through `lym gate test` and restored by editing the text back (`git diff` then showed only the intended changes):

- With `held[value]` disabled in `GatherRealignFacts`:
  - tier 0 failed 9 of 12 selected tests, among them the `TestRealignVerdict` rows and `TestAncestorSHAs_RejectsInvalidTip`, which was run with its `validSHA` check also removed;
  - the tier 1 subtest `RealignsTheBoardOntoASquashedOriginAndReplaysItsOwnCommit` failed.
- With `AncestorSHAs` cut to `rev-list -1`, `TestHistoryReads/AncestorSHAs_lists_every_commit_the_tip_holds` failed with `AncestorSHAs(B) = [B]; want [B A]`.
- With the `head == facts.LastHeld` guard replaced by `true`, `TestRealignVerdict/AnAbsentBoltWithCommitsPastTheWindowStaysDiverged` failed with `Folded = true; want false`.
- F3 and F5 add no test.

Checks run: `lym gate test --tier 0` over `./internal/fabriccore ./internal/gitrepo ./internal/fabricengine ./cmd/lym` passed, `lym loom lint-comments --base a422ff0cf76342f4cfd67104ba89a98c3731888d` reported ok, and the new subtest passed in tier 1.

## Self-check

The three forks each returned a report, saved beside this file as `round-1-fixer-report.lens-<lens>.md`.

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
