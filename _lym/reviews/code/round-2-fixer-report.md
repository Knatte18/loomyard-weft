---
dispositions:
  - id: F1
    disposition: to-parent
    reason: "The finding holds: no pause gate holds or marks the network git and GitHub calls of a pass the dobby runs in its own process, an adopt's hold included, although a pass in a process of its own was held. No fix at the finding's site is sound. Option (b), a hub-scope gate on the whole dobby process, was built and backed out: a fresh dobby owes a catch-up (dobbyengine recordStart), runs it synchronously before the tick hook that runs the hibernate carrier, and the catch-up's calls would wait at the gate under a hibernate's own hub pause, which only that carrier lifts. The gate wait also ignores the pass's context, so a cancel could not free a held pass, and (b) never holds a run's slug pause or an adopt's hold. Option (a) threads each call's slug and context through gitexec, githubclient, gitrepo and fabricengine, well beyond the finding's site. Parent's call: accept that a running pass is not held by any pause (the change description now says so), or send the run back to design option (a), with a gate wait that ends with the pass's context and leaves the dobby loop ungated."
  - id: F9
    disposition: fixed
  - id: F14
    disposition: fixed-differently
    reason: "The child starts with exec.Command and is ended only through runproc, as proposed, under a new role runproc.RoleBootstrap. Three differences. cmd.WaitDelay is kept: with no context it only closes the output pipes after the child has exited and signals nothing, and without it a process the child leaves behind could block an in-process pass, which holds the run's locks. Detach and registration apply to a pass run in process alone: a hand pass's child stays in its process's group, so Ctrl-C still reaches it, and an end of the run reaches it below the batten process. Such an in-process pass reads the cancel lock once more before it starts the child, since the watch polls up to 30 s apart and the removed CommandContext no longer kills a child started after the cancel's end."
---

# Fixer report, round 2

## What changed

- F14 (`d646dd067`, then `dd444ed67`): the child run moved to `internal/battencli/bootstrapchild.go`, which keeps `wire.go` within its file-length entry (lowered to 1691).
  `runproc.RoleBootstrap` added.
  No test added: the existing end row for an in-process host covers how an end reaches a registered child, and no test drives the `Spawn` seam's start itself.
- F9 (`d23336c64`): new subtest "a pass in flight holds the binary check" in `internal/dobbyengine/leftover_test.go`.
  Red-checked by dropping `len(d.flights) == 0` from the loop: it failed with `passes started, CheckBinary calls = 1, 2; want 1, 0`.
  The change description's Check by hand section now says the pass's panic path has no test.
- F1 (`1c3f1d3d9`, backed out by `78eeee80c`): the net change is the `setGateSlug` doc comment.
  The change description's Open risks now states that no pause holds a running pass and why.
  The backed-out commit's test went with it.

Verification: `lym gate test --guards` over the changed packages and tier 1 over `internal/beamcli` and `internal/battencli` passed on the final code.
Only comment lines in `bootstrapchild.go` changed after those runs, and `lym loom lint-comments` passed on them.

## Self-check

- fix-code-correctness, MEDIUM, a cancel cannot free a pass held at the new gate: fixed (the gate is backed out).
- fix-code-correctness, MEDIUM, `runBootstrapChild` doc gave a false reason and left a start window: fixed.
- fix-code-correctness, LOW, process-wide gate exemptions cover the passes: fixed (the gate is backed out).
- fix-code-correctness, LOW, a hand pass no longer passed Ctrl-C to its child: fixed.
- fix-code-consistency, BLOCKING, the new gate held the dobby's own loop: fixed (the gate is backed out; F1 goes to the parent).
- fix-proposal, BLOCKING, the gate deadlocks a restarted dobby under a hibernate's hub pause: fixed (backed out; confirmed in `recordStart`, `tick` and `primeTick`).
- fix-proposal, MEDIUM, a cancel cannot end a held pass: fixed (backed out).
- fix-proposal, MEDIUM, false reason and start window in `runBootstrapChild`: fixed.
- fix-proposal, LOW, Ctrl-C on a hand pass: fixed.

## Disputed

None.

## Deferred

None.

## Handed to the parent

- F1: see its `reason` above.

## Rulings

None reached this round.
