---
round: 1
focus:
  - "internal/farmserve runsession, runner and RunRunner: trace every end of a run (own exit, crash, cancel, lost connection, overdue, spool or unpack failure). Are the process group and the run-entry processes killed, the result read bounded, and the run directory removed before the slots are released, in that order and with no goroutine or descriptor left behind?"
  - "internal/farmserve unpack and spool, with internal/gitrepo treestream: can any tar entry write outside the run's tree while the server runs as root, and does the stream carry exactly the files and exclude patterns D10 names, including deleted-but-tracked files, symlinks, modes and submodules?"
  - "internal/farmserve scheduler and connection: check priority order, clamping, a cancel racing a grant, release of every slot and run directory on a lost connection, the free-space answer, and whether any Mux receiver or Serve-goroutine path can block."
  - "internal/farmserve ramroot and serve: is the reuse, remount and sweep order right relative to the server lock, and can the sweep or a mount-detection mistake delete or stack over something it should not?"
  - "internal/farmlisten relay, socket, drain and accept: look for races and deadlocks among buffer overflow, client close, farm loss, drain start and run end. Does each lease or run end exactly once, with ActiveRuns and the state record staying true, and does the one-farm rule hold under concurrent connects?"
  - "internal/gateslot farmlease and internal/farmwire: does every ctx end, socket close or drain refusal reach the caller as the right outcome (pre-run fallback or no result), with frame size limits and the protocol version checked on both sides?"
  - "internal/gatecli farmattempt and gaterun attempt: compare a farm attempt with runTierChecked and runTierCommands for env, guards, narrowing, path rewriting under the tree, output lines, record fields and the caller deadline. Where does the farm path differ from a local run?"
  - "internal/gatecli farmroute, tierrun and run: do D16's and the added entries' stay-local cases all hold, does every pre-run failure release the farm lease and run locally, is the local rerun the tier's only one with its listing taken after the local lease, and are the green record, phase hooks and a call cancelled mid-attempt handled as for a local run?"
  - "internal/gatecli pair and startFarmListener, status and report: can the start lock or drain wait hang a call or pair or cut an active run, and do status and report show what D18 asks, a record without Host included?"
  - "internal/buildvcs and the stamped prebuild: do the revision and modified flag reach the farm's prebuilt lym, and can a content-hash store or a stamp fallback give a local build or another run the wrong identity?"
  - "Tests and lists the diff changes (internal/farmlisten run_test, internal/farmwire tests, cmd/lym allow-lists, pattern/ files, docs/overview.md): is any check loosened without its trailer, and do the changed rules and docs match what the code does?"
---

Seed focus from the decision record, its added entries and the plan cards; the diff has not been reviewed.
