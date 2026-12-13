---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Fixed, with two targets moved. The delete branches in runMergeRecordDelete and not in deleteMergeState, which has no mutation recorder to hand the destroy.go primitive. The correspondence index changes in RecordCorrespondence and not in runCorrespondenceWrite, since a records commit reaches it too. gofrs/flock v0.8.1 opens with O_CREATE and no O_NOFOLLOW, so card 7 adds no-follow lock forms."
  - id: F2
    disposition: deferred
    reason: "Every child and file the finding names is now confined or opened no-follow, the records sync included. One gap remains: the host's records push (PushPairAnchored) keeps locks, the git exclude file and bookkeeping files in the records worktree and its git dir, which the tent writes, and follows links there. Card 12 states this as a bound. Closing it needs the parent to record one of two decisions: accept the bound as an exception to D7's no-follow rule, or have the plan open every file that push touches without following a link."
  - id: F3
    disposition: fixed-differently
    reason: "No records-only option existed, so PairPush and RunPush gain RecordsOnly. The change sits in a new push closure that ResetForTent installs, not in pushResetRecords. Two further paths that push the branch HEAD names are closed: the records commit's detached push and the takeover hand-over."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: ruling
    reason: "Parent decision: the wrapped host-git run stays under the freeze, and PATTERN-gitrepo-client-boundary keeps its entry."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "Every ask has a host answer. The proposed assertion, that a continue after reset --hard refuses with the recorded-merge-gone reason, is false: JudgeRecordedMergeGone passes a clean checkout with no merge head (internal/fabriccore/merge.go:255-276), and commit-tree would then commit. Card 6 adds HostConcludeRefusal, and card 8 asserts the gone reason only with a tracked change."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: ruling
    reason: "Parent decisions: ResetMoving takes its floor from the caller, and the host runner writes the per-operation log line."
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed-differently
    reason: "The literal matching is at the merge caller, as :(literal) pathspecs, and not --literal-pathspecs inside StageIntoIndex and IndexGitlinks. HostGit.Stage is a general verb whose pathspecs D7 takes from a request after --, so it keeps git's pathspec meaning."
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
---

# Fixer report, plan round 1

`lym loom validate-plan` answers ok after the last edit.
No test was added or changed in the tree, so none was red-checked.

## Changes

- F1: card 7 adds `fsx` open, rename and remove below a directory, no-follow lock forms and `removeTentFile`.
  Card 8 adds the records-side no-follow forms, the origin records read, and the symlinked-record test row.
- F2: card 12 runs the plan's and the sync's git confined, opens `run.lock`, the state lease, the report and the transcripts without following a link, and drops the origin-record read.
  The run plan's evidence bases open no file (`internal/runplan/suspect.go`), so the finding's plan-file item needed no change.
- F3: card 12 pushes the records side alone, with a test row driven by a hook after the move.
- F4: cards 7, 8, 12, 17 and the overview move the tenter test steps to `internal/testkit/lymbin`.
  `lymbin` may import `ptykit`: the deny list in `internal/testkit/enforcement_test.go` does not name it.
- F6: card 10 carries step, paths and batch into the live-run facts and joins on them.
- F7: cards 6 and 8, as above.
- F8: card 8 re-reads the own ref after a move and asserts the correspondence index.
- F9: card 14 drops the `merged` field; the help text states what a tented `merge-in` merges.
- F11, F12: card 11 waits on card 5, and card 10 on card 7.
- F13: card 14 edits `contracts/orchrole/role-benches.md`.
- F14: card 8 passes literal pathspecs and tests a bracketed path.
- F15: card 5 keeps the empty-tenter check as a wiring guard with no test row.
- F16: card 8 states the conclude message's sources and asserts the clean merge's message.
- F17: card 14 names the search and its result.
  It found one admitted verb that writes the code store: `cleanup --remote` fetches without `--apply`, and now refuses.

## Self-check

- fix-consistency 1, MEDIUM: fixed as proposed (`HostConcludeRefusal` takes the own tip).
- fix-consistency 2, MEDIUM: fixed as proposed (the sync's code probes run confined).
- fix-consistency 3, MEDIUM: deferred with F2; the card no longer cites D10 for it.
- fix-consistency 4, LOW: fixed as proposed.
- fix-consistency 5, LOW: fixed as proposed.
- fix-claims 1, MEDIUM: fixed as proposed, one fault with fix-consistency 2.
- fix-claims 2, LOW: fixed as proposed.
- fix-claims 3, LOW: fixed as proposed.
- fix-proposal 1, MEDIUM: fixed as proposed, one fault with fix-consistency 2.
- fix-proposal 2, LOW: fixed as proposed (stated as a bound).
- fix-affected-set 1, MEDIUM: fixed as proposed (`PushRun` returns the takeover error without handing over).
- fix-affected-set 2, MEDIUM: fixed as proposed, one fault with fix-consistency 2.
- fix-affected-set 3, LOW: fixed as proposed, one fault with fix-proposal 2.

All four forks returned a report.

## Disputed

None.

## Deferred

- F2, the records push's own files: see its `reason` above.

## Rulings

- F5: keep the wrapped host-git run under `lym tenter freeze`.
  Card 2 runs the freeze verb around the wrapper, keeps the PATTERN entry, and adds a freeze test; the overview says the same.
  Card 7 checks the policy's approval before its first wrapped git, since the freeze verb and `tenter run` share exit status 125.
  The parent needed no message.
- F10: record the floor and log-line rulings.
  The decision record holds both entries, and the overview and cards 6, 12 and 13 cite them.
  The parent needed no message.
