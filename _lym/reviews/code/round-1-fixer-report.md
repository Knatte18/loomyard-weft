---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The proposed rule for a failure inside ReconcileAll, restoring only paths that differ from prior and never removing a local file prior recorded absent, was not made. internal/hubreconcile/ensure_crossmodule_integration_test.go:226-227 pins that such a failure removes the local file the cross-module pass created, and a file the pass created cannot be told from one an operator created. That path still restores the whole snapshot, and its window is ReconcileAll's own run. Every failure after ReconcileAll returns restores only the files the applied results name, plus the beam file when values were renamed, and only while their bytes on disk equal what the walk left."
  - id: F3
    disposition: fixed-differently
    reason: "The reviewer's second branch was taken: no path was found. The sentence about a second halt is dropped from the change description and the resumeJudgeSession doc comment, and the reorder is kept. The drift commit's Root-Cause trailer is history and was not rewritten; commit 6a4987733 carries the correction instead."
  - id: F4
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

# Fixer report, round 1

F5 is `decision`-class and went to the parent; it is not in this report.

## What changed

Each finding has its own commit, oldest first.

- **F1** (`af16063fa`): `writeRunSettings` in `internal/battenshed/seamchild.go` records, under the producer's scratch directory, the modules whose local override it wrote.
  It writes that record, extended with the modules about to be written, before it writes any file.
  It then removes only a file of a module an earlier call recorded that the settings no longer name, and ends by recording the modules written.
  A local file it never wrote stays.
  The seam `RemoveLocalOverrides` now takes the modules to remove (`deps.go`, `internal/battencli/wire.go`), and `internal/battenshed/doc.go` states the rule.
  Tests: `TestSeedChild_RunSettings` rows now pin that a first call removes no file, and the interruption subtest pins that the next call removes the interrupted call's file and keeps an operator's.
  Red-checked: with the pre-write record changed to record only `earlier`, `TestSeedChild_RunSettings/ACallRunAgainAfterAnInterruptionRemovesWhatTheInterruptedCallWroteAndKeepsEveryOtherFile` failed at `seamchild_test.go:524` with the interrupted call's `loom` file left in the layer.
  The break was reverted and `git diff` was empty afterwards.
- **F2** (`76176ea5d`): `reconcileWorktree` in `internal/hubreconcile/walk.go` builds `written` from the applied results' files and the beam file after a rename, instead of a second snapshot of every config file.
  `ownWrites` restores a path only when it is in `written` and its bytes on disk still equal what the walk left.
  Every failure after `ReconcileAll` returns uses it.
  The doc comments in `walk.go` and `internal/hubreconcile/doc.go` say so.
  No test was added or changed: `TestEnsure_FailedPairCommitKeepsAConfigFileWrittenBesideTheWalk` and `TestEnsure_MovesKeysAcrossModules` still hold and passed.
- **F3** (`6a4987733`): the `resumeJudgeSession` comment no longer claims a second halt is dated against this step alone.
  No code changed.
- **F4** (`444ccf65a`): `frontDecision` in `internal/gatecli/detachfront.go` resolves a plain worktree of a hub's repository to the hub through `hubOfRepository`.
  Pool, keep-warm config and records dir are then the hub's, as `loadGate` has them.
  `frontCall` gains `plainRoot`: the tree identity the front compares is the plain worktree's, and `registerRunner` registers no pair for such a call.
  Its doc comment says so.
- **F6** (`b4f8cbd5b`, then `7fd28f643`): the `keptAsksDir` comment and `internal/driftengine/doc.go` state that the ask machinery writes the copies and reads them back into the live record and reports, and that an edit there by another process goes unseen.
  The second commit corrects the first after a self-check fork showed the reports are rewritten from the copies whether or not they are missing.
- **F7**: `_lym/landing/summary.md` names the blast radius `hub`.
  `lym loom validate-description` answers `ok: true`.

A later gate round found six comment lines that broke a sentence at a comma.
They are in `seamchild.go`, `internal/driftengine/doc.go`, `judgesnapshot.go`, `internal/hubreconcile/doc.go` and `walk.go`.
Each is now whole sentences, one per line, with no change to what the comment says.

The change description also gained the F1 and F2 rewrite of the #378 section, the F3 sentence, the F4 note and two twin corrections from the self-check.

## Disputed

Nothing.

## Deferred

Nothing.

## Rulings

None reached this round.

## Self-check

All four forks returned a report, saved beside this file as `round-1-fixer-report.lens-<lens>.md`.

- fix-code-correctness, LOW: four added comment lines over 120 characters. Fixed in `7fd28f643`.
- fix-consistency, LOW: `internal/battencli/run_test.go` stub still named its parameter `keep`. Fixed in `b1894e7c0`.
- fix-consistency, LOW: the change description's #382 section still said the ask machinery "mirrors" the live record. Fixed.
- fix-consistency, LOW: the change description opened with a tally, "Four independent bug fixes, one commit each". Fixed.
- fix-proposal, MEDIUM: the kept-ask comment said the live reports are seeded only when missing. Fixed in `7fd28f643`.
- fix-affected-set, LOW: `lym gate report` in a plain worktree still read the worktree's own run-log dir while a gate test call writes the hub's (`run.go:171`). Fixed in `e8bf26ad5`.
- fix-affected-set, LOW: the stale `keep` parameter name, the same finding as the consistency fork's. Merged and fixed.
- fix-affected-set listed the other `resolveHub` fallbacks (`farm.go`, `status.go`, `pair.go`, `farmssh.go`, `redfirst.go`, `cardfixer.go`) as unread. I did not read them either, and none was changed.
