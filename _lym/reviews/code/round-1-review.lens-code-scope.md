```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the goal points of the decision record and its added entries.

**Decisions** (the record has no plan, so these are the goal points under `## Goal` plus the one added entry):
- **G1:** a lease hosts a follow-up run. `runFarm` calls `checkBudget` before `release()`, with a rerunner that runs through the held lease.
- **G2:** Neve reaches the farm over a private network such as Tailscale, with no router port and no dynamic DNS.
- **G3:** the farm listener serves only the private network address, and the caller names the farm by that address.
- **G4:** plain SSH with a port forward was weighed and rejected. This is rationale only and asks for no change.
- **G5:** send a delta. The farm keeps a clone per hub, and a run sends its base commit and the diff on top.
- **G6:** `septim-farm-trial` measures send time and total time on the guest network and on the home LAN.
- **A1:** the parent's added entry drops the `septim-farm-trial` measurement from this task.

**Changes and what they trace to:**
- **C1, follow-up run under a held lease → G1.** Hunks:
  - `farmlisten`: `relay.go` (`rerun`; `end` no longer forgets the relay), the `socket.go` loop, `drain.go` `runEnded`, `doc.go`.
  - `farmserve`: `connection.go` (`endRun`, `callerRun.over`, `cancelRun`), `ramroot.go` (`empty`, `makeWorkDirs`), the deferred `empty` in `runsession.go`, `doc.go`.
  - `gateslot`: `farmlease.go` (`receive` and `readRun` keep the connection after a result), `doc.go`.
  - `farmwire`: `doc.go`, and `ProtocolVersion` 5→6.
  - Tests: `socket_integration_linux_test.go` "AFollowUpRunRunsOnTheSlotsOfItsLease" and the `runsession` `checkCleanedUp` change.
  - Forced edits: the protocol-6 test strings in `relay_test.go`, `socket_test.go` and `state_test.go`, and the explicit `first.Release()` in `ramroot_integration_linux_test.go:306`.
- **C2, budget re-run on the farm under the lease → G1.** `farmroute.go:207-210` moves `checkBudget` before `release()`, and `rerunOnFarm` is at `farmroute.go:228-236`.
  - Forced: removing `rerunOnOwnSlots` from `budget.go`, now unused, and the doc's "after the farm gave no verdict" wording.
  - Test: the `farmroute_integration_linux_test.go` row, which counts runs and checks none started after the release.
- **C3, the listener on one address, and the farm told that address alone → G3.**
  - `pair.go`: the `--listen` flag and its refusal, and the `pickListenAddress` host handling.
  - `farm.go`: `farmCandidates` takes the listen address and `bindsEveryInterface`; the listen help text.
  - Simplifying `newFarmPairing` in `farmssh.go`.
  - Tests in `farm_test.go`.
  - Keeping the written host on a port re-pick is forced by G3: without it a `--listen` host would widen back to `0.0.0.0`.
- **C4, `docs/gate-farm.md` "Reaching the farm away from home" → G2.** It also names the farm by its tailnet address in `--ssh`, which covers G3's second half.
  - The doc's claim that the setup script points the SSH port on every Windows address matches the existing portproxy on `listenaddress=0.0.0.0` (`farmssh.go:186`). G2 needs no new forward.
- **C5, per-hub store and delta transfer → G5.** Hunks:
  - `gitrepo`: `treepack.go` (`HeadTree`, `PresentTrees`, `TreePack`, `WorktreeChanges`, `TakePack`, `CheckOutTree`), `WriteFilesTar` in `treestream.go`, `doc.go`.
  - `farmserve`: `treestore.go`, `unpack.go` (`unpackOver`, `treePath`, `removeTreePaths`), `layOutFromStore` in `runsession.go`, `trim.go`, the `ramroot.go` sweep exemption, the `dial.go` store wiring, `connection.go` `answer.Trees`.
  - The new fields in `farmwire/runmessages.go`, and the constants in `lymdirs/dirs.go`.
  - `farmattempt.go`: `Delta`, `treeDelta`, the frame-cap fallback, `encodedBytes`.
  - The `gitrepoboundary_test.go` pins and the doc's "What a run sends".
  - Tests: `treepack_integration_test.go`, `treestore_integration_test.go`, `unpack_test.go`.
  - Forced: the `farmrun_integration_linux_test.go` and `farmattempt_integration_linux_test.go` signature changes.
- **C6, commit 0574fc5e (comment wraps) and commit 442dd2812 (pins, go-git reads, a rename the vocabulary check flagged).** Both are forced by gate fixes on C1–C5.

**Decisions and the changes that build them:**
- G1: C1, C2.
- G2: C4.
- G3: C3, C4.
- G4: none needed.
- G5: C5.
- G6: none. The diff makes no measurement, which A1 settles.
- A1: honoured; the change description's design decisions say so.

**Findings:**

1. **LOW, class `decision`, at `internal/farmserve/treestore.go:494` and `internal/gitrepo/treepack.go:75`.** G5 asks for a clone per hub and a run that sends its base commit and the diff on top. The diff builds something else:
   - The farm keeps a store of tree objects with no commits.
   - A run sends a pack of the base tree's missing objects, then a tar of whole changed files.
   - It also sends a list of removed paths; no commit or diff travels.

   The goal itself, kilobytes instead of megabytes, is met. But no `Added after Discussion` entry records the change of mechanism; only the writer's own claim does ("The store holds trees, not commits", `_lym/landing/summary.md` Design decisions).
   - Evidence: the decision record's `## Goal`, Idea bullet "the farm keeps a clone per hub, and a run sends its base commit and the diff on top"; `treestore.go:494-495` "It holds no commit"; `farmattempt.go:262-281` `Delta`.
   - Fix: leave the code in place. The parent rules on the tree store and changed-files transfer standing in for the clone and commit diff.

No unrequested scope found: every hunk traces to G1, G2, G3 or G5, or is an edit those changes force.

Tool calls:
- `grep` for portproxy and listenaddress in `internal/gatecli`: to check G2's "no port forward from Windows into WSL2" against the doc's setup-script claim. The manifest did not include `farmssh.go`'s setup script.

No throwaway repositories created.
