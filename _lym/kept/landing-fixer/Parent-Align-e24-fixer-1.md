verdict: fixed

## Parent changes

- eb72fe67a (tenter v0.4.0, shipped agent policy mirrors tenter's lym-agent policy): no conflict. The old `lym-state` read grant D7 cites is replaced with reads of named entries of `~/.local/state/lym`, and neither `lym-host` nor `tenter-git` is among them, so a tent no longer reads the stage copies or the host-git config dir. D7 needs only that the tent writes neither, and that still holds. The admin dir of a linked worktree stays writable, as D7 and D10 assume. Two comments that still said a confined session reads them were corrected (c10a503dc). The host-git policy's tier1 test (`TestHostGit_RunsEachOperationOnTheOwnBranchUnderThePolicy`) and `TestHostMerge_StepsActOnTheOwnBranchOnly` pass under tenter v0.4.0 on this machine; on the farm machine they skip because it lacks Landlock.
- eb72fe67a, also: `tenting.forAgent` now creates the Go caches, and the grants-section reader moved to `grantssections.go` and returns a struct. The task's host-git constructor builds against it, so no conflict.
- 292a8ffc5 (planglyph runs quarry's git through gitexec and the tent freeze; `gitexec.CheckFloor` unexported): no conflict. The task calls neither, and the task's `gitexec.RunWrapped` stays under the freeze, as the record's freeze decision requires.
- 9128f0e55, bbd918bc8, 861c44fff (burler fork audit, shell words, git config): the parent drops `internal/burlerengine/cluster.go` from the file-length ratchet. The task does not touch burler, so no conflict.
- 7fbb265ff, 5f8ba2750, 3b248e465, cc4adf16d (dobby triage batching, release, bundle titles, board-lock retry): outside D7 and D10, so no conflict.
- 04b6ea878 (creel exception in the hub-write refusal), f22e85a25 (broker test approval kept out of the account's tenter store), ee5f1a9ab (keep-warm cap seam, plan review limits), 00a3da6d1 and e245245ee (research reports): none touches a decision of the record, so no conflict.

## Fixes

- 149b879d4: moved `runActiveNoFollow` from `internal/websterengine/runlevel.go` to its one caller's file, `reset.go`. runlevel.go was 1508 lines against its ratchet entry of 1494 and is now 1494 (`TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`).
- fbb6ce974: added `internal/testkit/lymbin/tenter_linux.go`, the test fixture that installs and approves tenter, to the spawn-observability allowlist as not governed (`TestSpawnObservability_ProductionSpawnsAreLogged`).
- 3e6ea4228: added `gitexec.RunWrapped` to the tier0 banned tokens. Its only test callers are tier1 (`TestTierPurity_UntaggedTestsSpawnNothing`).
- c10a503dc: corrected `lymdirs.LymHostDirName`, `lymdirs.TenterGitDirName` and `pattern/PATTERN-lym-files.md`. They no longer say a confined session reads those directories, which the parent's agent policy no longer allows.
