```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to a goal point of the decision record, and checked that every goal point has a change building it.

**Goal points** (from the record's `## Goal`; it has no `Added after Discussion` entries):
- **G1:** a farm user's server follows the release, so a deploy on a farm-user machine reaches it. It no longer waits for a push or a setup-script rerun, and the follow loop now runs in farm-user mode.
- **G2:** a verified-release directory the farm user can read, which tools/deploy and the operator's state directory don't provide today.
- **G3:** a design, under PATTERN-lym-release, for how the farm user's server follows that directory.
- **G4:** the accepted F3 gap statement ("as docs/gate-farm.md states") is replaced once the gap closes.

**Changes, each mapped to a goal point:**
- **C1, the share directory and its setup → G2.**
  - `netdirs.FarmReleaseShareDir` and `ReleaseShareLymName` (`netdirs.go:154-160`).
  - The setup script's `install -d` line (`setup.go:364`).
  - `peerengine.Dirs.ReleaseShare` with its `UserDirs` default (`dirs.go`).
  - `PeerSetupRevision` raised to 2 (`setuprecord.go:20`), which `lym peer start` reads through `staleSetupReason` (`start.go:177`).
  - The `peerengine/doc.go` line.
- **C2, `lymrelease.Share` with `share.go`, `share_test.go` and the `lymrelease/doc.go` paragraph → G2.** This is the publisher into the readable directory.
- **C3, the peer service calls `Share` → G2.** `PeerService.Release`, `shareRelease`, the `runPeerServiceMode` wiring and the `RunPeerService` doc (`peerservice.go`).
- **C4, the farm server follows the share → G1 and G3.**
  - `sharedrelease.go`.
  - `followRelease` factored out of `followInstalled` (`installedrelease.go`).
  - `Options.ReleaseShare` and the `serveStored` start in farm-user mode (`serve.go`).
  - `serveOptions` setting the option, and clearing it under `-test-root` (`modes.go`).
- **C5, `update.go` → forced by C4.** It adds the `shared` field, the shared-update refusal in `begin`, and nil-`conn` guards in `await`, `dropUnpinned` and `giveUp`. These are the call sites an update with no caller reaches.
- **C6, `keepsPreviousBinary` extracted in `push.go` → forced by C4.** `takeShared` reuses it.
- **C7, the doc updates → G4, forced by C1–C4.** `docs/gate-farm.md` (the farm-start paragraph, the setup-script paragraph, the F3 sentence and the new section) and the "Update" and "Shared release" sections of `farmserve/doc.go`.
- **C8, the new clause in `pattern/PATTERN-lym-release.md` → G3.**
- **C9, the `peerengine_test.go` expectation moved from `revision=1` to `revision=2` → forced by C1.**
- **C10, `sharedrelease_integration_linux_test.go` → forced by C4.**

**Each goal point, with the changes that build it:**
- **G1:** C4, with C5 and C6 forced by it.
- **G2:** C1, C2 and C3.
- **G3:** C4 and C8.
- **G4:** C7.

**Findings:** none.
- Every change traces to a goal point or is forced by one that does.
- No goal point is left unbuilt.
- No commit in the range carries a `Pattern-Departure:` trailer, and none is needed.

On focus item 7 (does tools/deploy publish into the share?): the goal does not ask tools/deploy to write there. It only says that tools/deploy does not provide a readable directory today. The diff makes the operator's peer service the share's one writer (C3). That service picks up a production deploy's signed release, which `tools/deploy/doc.go` says a deploy writes on a machine that holds a release key, within one sync. So the publisher the goal needs exists, and the deploy route reaches the share through it. This is not a scope gap.

- On a farm-user machine without a release key, a deploy writes no release, so nothing is shared.
- `docs/gate-farm.md` and the change description both state this limit.
- Whether that wording overclaims for "a deploy on the machine" is left to the handler or code-affected-set.

Tool calls: none; my context already held everything this lens needed. I created no throwaway repositories.
