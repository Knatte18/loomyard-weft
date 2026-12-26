---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    location: internal/landingshed/finalize_batch.go:670
    summary: "A batch gate that a hub pause stops after it rewrote a tracked file comes back from Verify as dirty, and that result is bisected and can mark an innocent queued run failed."
    fix: "In `gateChainCommit`, make the `gate.verify` wrapper call `verify` again when the result is `verifytree.StatusDirty` and the discard put at least one path back. Have `discardGateChanges` return the discarded paths beside its error, and loop in the wrapper: call `verify`, call `discardGateChanges(commit)`, and return `result, errors.Join(err, discardErr)` unless `err` and `discardErr` are both nil, `result.Status` is `verifytree.StatusDirty` and the discarded list is non-empty, in which case go round again. A tree dirty only with untracked files discards nothing, so the loop ends there and the dirty result stands. Add a short comment with the reason: a pause can stop the command inside one verify call, which then finds the stopped command's own changes. Update the doc comments of both functions to match. Add one row to the table of `TestLeadBatch_GatesTheChainAndActsOnItsVerdict` in internal/landingshed/finalize_batch_test.go: results `{Status: verifytree.StatusDirty, Dirty: []string{\"packages.lock.json\"}}`, failing, failing, passing, crashed; logs `\"\"`, `bothTiers`, `failureReport(tier0Lines...)`, `\"\"`, `\"\"`; wantCalls whole, whole, rerun, probe, whole; wantMarked five times false; wantHalt `HaltRunnerCrash`. The row's outcome was derived by reading and not run: confirm that it fails without the loop."
    origin: lens:code-correctness
  - id: F2
    severity: MEDIUM
    class: scope
    location: internal/testkit/envkit/envkit.go:284
    summary: "The new seam `DetachDeps.Discard` is missing from two places that list every seam: envkit's full `DetachDeps` fixture and battencli's `intentionallyNil` table."
    fix: "Add `Discard: func() ([]string, error) { return nil, nil },` between `Checkout` and `Restore` in the `landingshed.DetachDeps` literal of internal/testkit/envkit/envkit.go. Add `\"Landing.Detach.Discard\": \"loom-only seam, batten lands no branch\",` between the `Landing.Detach.Checkout` and `Landing.Detach.Restore` rows of `intentionallyNil` in internal/battencli/rig_test.go. Then run `lym gate test ./internal/testkit/envkit ./internal/battencli --tier 0`, which holds `TestFullEnv_FillsEverySeam` and `TestWire_EverySeamFilled`."
    origin: lens:code-affected-set
---

The diff makes the change the board entry asks for.
Each batch gate run's changes to tracked files are discarded on the detached chain commit, through the existing reset executor in `destroy.go`, and the worktree can then go back on its branch.
Two findings stand, neither blocking.

No test ran in this review.
Two tier0 calls of `lym gate test`, one for `./internal/battencli` and one for that package and `./internal/testkit/envkit`, ended in a farm fault because no farm was connected.
Both findings therefore rest on reading the code.

### [MEDIUM] A pause during the batch gate can blame a run for the gate's own changes

**Location:** `internal/landingshed/finalize_batch.go:670`

**Issue:** The wrapper discards only once `verify` has returned, but `Verify` can run its command more than once in a call.
When a pause passes its grace end, `Verify` stops the command, waits for the resume and loops back to its dirty check (`internal/verifytree/verify.go:464-503`).
If the stopped command had already rewritten a lock file, that check returns `StatusDirty` and no gate runs.
The wrapper then discards the files, so the restore succeeds and the dirty result goes on to be judged.

- `verdict` gives a dirty result a reason, and `judgeBatchGate` returns `batchGateBlames` for it (`internal/landingshed/finalize_batchgate.go:33-43`).
- `bisectBatch` then gates a prefix. In a batch of two whose first commit passes, the second run gets the outcome `failed`, though nothing failed on its work.
- Before this diff the failed restore halted the row first, so the false blame is new for this case.

The case is reachable.
The landing gate has a pause hold (`internal/loomcli/landingdeps.go`, `VerifyHold`), and a hub-wide pause still counts while the run holds the parent lock (`internal/verifytree/hold.go:30-46`).

### [MEDIUM] Two listings of the landing seams lack `Detach.Discard`

**Location:** `internal/testkit/envkit/envkit.go:284`

**Issue:** The diff adds the seam to loomcli's `intentionallyNil` and to the literals in landingshed's tests, but not to two other places.

- `envkit`'s fixture sets the other four `DetachDeps` fields. `NilSeams` reports every nil func outside `nilLegal`, which I found no `Detach` entry in, and `TestFullEnv_FillsEverySeam` wants none reported.
- `internal/battencli/rig_test.go:309-312` lists the other four `Landing.Detach.*` paths. `TestWire_EverySeamFilled` fails for a nil path the table lacks (`internal/battencli/wire_seams_test.go:104-109`).

By reading, both tests fail on this tree.
The finding is about the two missed sites, which the fix must reach whatever the gate reports.

## Rejected

- **A changed submodule is reported as put back** (lens code-correctness, NIT): the landing still halts and names the path, and only a log line would be inexact. Nothing in the task or the code points to a gate that changes a submodule's content.

## Focus questions settled

- **Interrupted gate:** a leader killed after the gate rewrote a tracked file does not recover by itself. `RestoreDetached` leaves a dirty worktree alone, `resumeRestore` returns nil at Finalize, and `detachedStop` halts naming the paths. The answer key asks only for the discard after the batch gate, so this is no defect. A cancelled gate is covered, since the discard takes no context. The pause case is F1.
- **Other gates:** a run that gates alone still stops on `gate.clean` "after the verify" when its gate rewrites a tracked file (`gateAndFix`). The answer key covers the batch gate alone, and the outcome text in `docs/research` names a landing batch's gate, so it claims no more than the change does.
- **Safety of the reset:** `gateChainCommit` checks the worktree clean at the chain commit before the first run, and `DiscardDetachedChanges` refuses a worktree on a branch. Staged changes are reset too. After a gate command that moves HEAD, the reset goes to the new HEAD, and the task branch does not move.
- **The wrapper:** the probe, the whole gate, the config-refused retry and the rerun of failed tests all pass through it. A discard error joined onto a result ends the call as a failure, and a worktree still dirty then halts in the deferred restore.
- **Tests:** by reading, the new assertions in the three named test files fail without the change, and the batch flow in `internal/loomcli` uses the production `Discard` wiring. No test covers a failing discard. That path lands nothing, so I raise no finding for it.
- **The move:** the three declarations moved verbatim, and the ratchet entry matches the file's 1022 lines. The file headers, `docs/overview.md` and `pattern/PATTERN-landing.md` match the code, apart from the pause case in F1.
