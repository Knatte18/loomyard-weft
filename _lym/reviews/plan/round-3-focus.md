---
round: 3
focus:
  - "`_lym/plan/08-resume-restores-detached.md` with `internal/loomcli/sharedbootstrap.go`, `internal/loomcli/arm.go` and `internal/loomcli/landingbranches.go`: starting from `lym loom step` and `lym loom run` on a task worktree left on a detached HEAD, with and without a detach marker, does every call before `Shed.Step` or `Shed.Run` succeed so the restore is reached, and does a planned test drive that arming path?"
  - "`_lym/plan/08-resume-restores-detached.md` with `internal/shedverbs/step.go`, `internal/shedverbs/loop.go` and `internal/sheddriver/driverules.go`: when the restore is refused, what status, stop kind and way forward does each of the step verb, the run verb and the Go driver produce, and who receives it?"
  - "`_lym/plan/07-finalize-queue-entry.md`: for a fresh `Call` on a run whose queue entry is `landed`, or becomes `landed` through the `parentMergeTip` backstop, is there any route that merges the parent into the task branch, runs a resolver, clears the outcome or lands again, including after a later parent commit rewrote a file the run changed?"
  - "`_lym/plan/04-fabric-detached-checkout.md` with `internal/fabricengine/junction.go`: on a hub with a subpath anchor, is the detach marker excluded from the code checkout's status, and does every reader and writer of the marker, in that card and the cards using it, resolve the same path?"
  - "`_lym/plan/11-fabric-lock-backstop.md` with `internal/runpusher/newdeps_integration_test.go`, `internal/testkit` and `hubforge`: with the imports the card adds from `fabriccli` to `runpusher`, does every test package in both compile without an import cycle, and do the card's targets cover every file and symbol it moves or creates?"
---

Each entry covers an area where the plan needs a fresh read after this round's fixes.
