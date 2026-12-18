```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which traces each change in the diff to the goal points of the decision record.

**Decisions.** The answer key is the decision record alone. It has no `Added after Discussion` entries.
- G1: make the pause-after-Finalize wait on the parent lock block until the lock frees, or clear the pause when goto re-enters the row.
- G2: make the halt note name the lock holder's expected release, or a verb that waits on it, instead of a goto that re-halts at once.

**Per change, the decision it traces to:**
- C1, the pause seam becomes `ConsumePause`, which clears `pause_after` and `pause_after_by` when the wait ends. Files: `internal/landingshed/deps.go`, `parentguard.go` (`consumePause`) and `internal/loomcli/landingparentlock.go` (`parentLockDeps`).
  - Traces to G1. It takes the goal's second option: the pause is cleared once it fires, so any re-entry of the row (goto, relaunch or resume) waits in the queue again.
- C2, the halt note in `parentguard.go` `ensure` now says the pause is cleared and names `lym loom resume`, which waits until the holder frees the lock.
  - Traces to G2: it is the "verb that waits on it" option.
- C3, the `lym loom pause` help in `internal/loomcli/cli.go` and the package doc in `internal/landingshed/doc.go`.
  - Forced by C1: the old help said the condition stays recorded until goto clears it.
- C4, the rename across tests and fixtures. Files: `internal/battencli/wire_seams_test.go`, `internal/loomcli/wiring_seams_test.go`, `internal/testkit/envkit/envkit.go`, `internal/landingshed/finalize_unlocked_test.go`, `guardedrows_test.go`, `parentguard_test.go` and `internal/loomcli/landingdeps_test.go`.
  - Forced by C1 and C2: the seam was renamed and the note text changed. The new two-call test pins the clear-once behaviour.
- C5, the parent lock seams move out of `landingdeps.go` into `landingparentlock.go`, and the ratchet entry in `cmd/lym/filelength_test.go` drops from 1160 to 1061.
  - Forced by C1 under `PATTERN-file-length`: C1 grows `landingdeps.go`, which may only shrink. The new file has 139 lines and `landingdeps.go` now counts 1061, which matches the new entry.

**Per decision, the changes that build it:**
- G1: C1, with C3, C4 and C5 forced by it.
- G2: C2, with C4 forced by it.

**Findings:** none. Every change traces to a goal point or is forced by one that does, and both goal points are built.

Tool calls: none, since my context already held everything this lens needed. Throwaway repositories created: none.
