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
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed-differently
    reason: "websterengine has no WriteReport; the reports are written with runplan.WriteReport, the writer that exists. The transcript is a recording cut to one text turn, as proposed."
  - id: F10
    disposition: fixed-differently
    reason: "The way forward names the target commit instead of HEAD and asks for a re-run of the reset after it: the confined session can move HEAD, so `read-tree HEAD` could load another branch's tree."
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
---

# Fixer report, round 1

## What changed

Commits, oldest first: `9dddf86a0` (the grouped findings), `14c612f00` (F12), `0d787f2e9` (F14), `853b6ee12` (gate finding), `b495a8194` (self-check).

- F1: a host merge-in refuses a HEAD that does not resolve to the own branch's tip (`fabriccore.HostMergeHeadRefusal`, `merge.go` `readDirty`).
- F2: the records `index`, `config`, `packed-refs` and `refs` are refused as links, from `UseHostRecords` on; the branch refs are checked before a swap or push.
  The unchecked objects directories are named as a bound in `internal/fabricengine/doc.go`.
  That `git config` and `packed-refs` writes follow a link is still unverified.
- F3: the stage index removal moved into `destroy.go`; the destructive guard bans `fsx.RemoveBelow(` and `fsx.RenameBelow(`.
  The only callers in `internal/fabricengine` were in `destroy.go` and `copyIndex`.
- F5: `fabriccli` takes `InstallHostMergeRunner`, implemented by `creelcli.RunHostMerge`; the merge step names moved to `fabriclayout`, which `strandbroker` aliases.
- F6: `dotgit.ParseHead` and `dotgit.ParseMergeHead`.
- F7: the conclude action carries the record.
- F8: new kit `internal/testkit/hostrunkit`; the kit import rules pass.
- F9: see its reason; the recording fits the reset's audit, since the host reset tests pass with it.
- F10: a held `index.lock` refuses before any move, and a failed tree reset moves the branch back when nothing was pushed.
- F11, F15: in `hostreset.go`, with the F11 clause also on the unreadable-answer failure.
- F12: `BuildLandingChain` uses `MergeTreeStages`.
  The queue batch reaches it through `landingshed/finalize_batch.go` and `loomcli/landingdeps.go`.
  Whether any Finalize runs inside a tent I did not establish; the change holds either way.
- F13: a failed host merge step answers its unresolved paths.
- F14: the pattern's Remote-refs lock section names the exception.
- F16: constants for the merge state names; `mergeStateFiles` moved to `hostmerge.go`, which keeps `destroy.go` at its line ratchet.
- Gate finding, not from the review: the test-only-code guard failed on `claudeengine.forEachTranscriptLine`, which no production code called.
  It moved into its test file.

No existing assertion was loosened.

## Tests and red checks

Each was run with the covered code broken and failed, then passed with the code restored.

| Test | How it failed |
| --- | --- |
| `TestParseHeadAndMergeHead` | a detached HEAD read as symbolic; a ref outside the branches read as a branch name |
| `TestHostRunRules`, both HEAD refusals | the refusal was empty |
| `TestMergeFlows`, `TestMergeLifecycleFlows` | the conclude action without its record |
| `TestNoDestructiveBypass_FabricengineProductionSource` | `fsx.RemoveBelow(` back in `hostgit.go` |
| `ALinkedRecordsIndexRefuses` | without `index` in the list, git's own error instead of the link refusal |
| `ADetachedHeadBelowTheOwnTipRefuses` | the merge-in succeeded and moved the branch |
| `ResetMovingMovesTheOwnBranchAndRefusesBelowItsFloor` | with the lock check and the undo removed, both new assertions failed and the branch stayed moved |
| `TestSmokeTentedMergeTaskRunsItsStepsOnTheHost` (tier2) | the continue envelope had no `unresolved` |

The `index.lock exists` and `moved back` assertions were broken together, not one at a time.

No test covers F11, F12, F15, the message of a failed reset after a push, or the remote-refs directory check before a fetch.

The final gate (tier0, tier1 and guards over the changed packages, then the tier2 smoke test) passed on this machine.
On the farm machine the memory guard twice killed the `cmd/lym` test binary in tier1 (`TestCSharpFixtures_CompileWithDotnet` was running),
and the host git tests were skipped there for want of the Landlock ABI.

## Self-check

- fix-code-correctness, LOW, `ParseHead` accepts `ref: <own>` with no `refs/heads/`: fixed.
- fix-code-correctness, LOW, the undo-failed message says the branch stayed at the target and can gain a second way forward: fixed.
- fix-code-consistency, LOW, the two fetch paths do not check `refs/remotes/origin` for links: fixed.
- fix-code-consistency, LOW, `HostMergeIn`'s doc omits the HEAD refusal: fixed.
- fix-proposal, LOW, `ParseHead` accepts `ref: <own>`: fixed, merged with the first line.
- fix-proposal, LOW, the way forward reads HEAD and names no re-run: fixed.

## Disputed

## Deferred

## Rulings
