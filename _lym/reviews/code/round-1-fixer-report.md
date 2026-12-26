---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "Made the proposed change, and gave each other language's gathering a bound of its own, since under one shared bound a stalled fetch of one language also dropped the later ones. Added no return for an ended ctx: the old loop never returned for one, so there was none to keep."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "The proposed reorder alone leaves the review's own case broken: a farm that keeps off every row answers its Provision down with the first row's cause, and both Farm() and queueLease read that down cause first. The row case now stands ahead of the down case in listenerLeaser.Farm, and queueLease judges the request's row ahead of the down cause."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
---

## Changes

- F1: a toolchain of a version no farm keeps counts as unread, at the listener's start and at its reread.
  The farm's Hello names the languages it runs.
  It is sent no toolchain of another language, and is asked for none as an extra.
  After the self-check, the listener also refuses a run of such a language before the tree is sent,
  and the cause for an unkept version names the version instead of asking to put the program on PATH.
- F2: the dependencies of `gate.farm.toolchains` languages are added before the unlisted ones.
- F3: another language's slow dependencies are left out with a warning, and the run goes ahead.
- F4: `lym gate status` shows `row_refusals`, and the way forward of `failPlacement` names the tier's row.
- F5: `checkFarmRunsBeside` checks which toolchain picks each language's dependencies, for every table row.
- F6: each run of a hub with every row kept off is told its own row's cause.
- F7 to F10: help, package doc and comment wording.

One gate run covered the union of the changed packages before the per-finding commits, not one run per commit.
The commits of a group touch no file of another group.

### Red checks

Each was run with its code broken, failed, and was restored.

- `TestRunFarmAttemptJudgesOnTheCallersSide`, the other-language stall row: failed with `fallback = "context deadline exceeded"`.
- `TestKindRegistries_CoverEveryDeclaredKind` (through `checkFarmRunsBeside`):
  failed naming dependencies picked by a toolchain with no version.
- `farmserve` `TestRun`, the greeting row: failed on the Hello without `Languages`.
- `TestDecodePairing/FieldNames`: failed on the `Hello` field names with the tag renamed.
- `TestListener/AFarmThatKeepsTheTiersRowOffItselfIsRefusedForThatRow`: failed with the `go` cause.
- `TestRunToolchainAdmission/AFarmIsAskedForNoToolchainOfALanguageItDoesNotRun`: failed with rust still asked for.
- `TestRunToolchainAdmission/ARunOfALanguageTheFarmDoesNotRunIsRefused`:
  failed with no refusal before the refusal was in the tree.

### Changed behaviour with no test of its own

- The order in `queueLease`, the separate bound per language, and `admitHub`'s row refusals for a hub with every row kept off.
- The unkept-version check and its cause, and the Provision's filtering by the farm's languages.
- The listed-first order of F2 and the `row_refusals` status key.

## Self-check

- fix-code-correctness, BLOCKING (F6 unreachable behind the down cause): fixed differently, with the `queueLease` order changed too.
- fix-proposal, BLOCKING (the same F6 defect): merged with the line above.
- fix-proposal, MEDIUM (a run of a language the farm lacks ends as no verdict): fixed as proposed by the premise, with a refusal in the listener.
- fix-code-consistency, MEDIUM (`farmlisten.Options.ExtraToolchains` doc): fixed.
- fix-code-consistency, MEDIUM (`farmcaller` package doc): fixed.
- fix-code-consistency, LOW (`farmdoc.go` status keys): fixed.
- fix-code-consistency, LOW (`farmserve` package doc on row refusals): fixed.
- fix-proposal, LOW (wrong way forward for a development build of Go): fixed.
- fix-proposal, LOW (one dependency bound shared by all languages): fixed.

## Disputed

## Deferred

## Handed to the parent

## Rulings
