```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the change set's agreement with its sibling callers, docs and tests (lens fix-code-consistency).

**Findings**

1. **MEDIUM — F1 twin left as it was.** The fix removes only the `SetGateSlug` write from in-process passes. The same process-wide gate has other writers, and none of them is guarded for `c.inProcess`.
   - Evidence: `internal/loomcli/pusher.go:153` and `internal/fabricengine/remoteteardown.go:623` call `pauserecord.SetGateExemptAll()`. `SetGateExemptAll` swaps the one installed gate for the whole process and restores it on return.
   - Likely path: the Land and Worktree-Teardown rows of an in-process pass reach `remoteteardown.go`, so a pass could exempt the dobby and every other pass from pauses while it runs. I did not read the call chain, so reachability is unverified.
   - The review named only `SetGateSlug`; this is the same defect class on the same gate.
   - The new `setGateSlug` doc comment and the summary open-risk bullet describe only the slug. They are silent on the exemption writers.

2. **LOW — F2 set not covered.** The fix puts only the bootstrap child (`wire.go` Spawn) under `exec.CommandContext`. These other `exec.Command` sites on the batten and shed path stay context-free:
   - `internal/shedverbs/loopkeeper.go:47`
   - `internal/shedverbs/loopwait.go:160`
   - `internal/battencli/cli.go:709`
   - I did not read them, so whether they block the pass is unverified. If any does, a cancel still leaves the pass holding the driver lock.
   - The summary open-risk bullet says only "a child that ignores its context", with no list of which children do.

3. **LOW — stale doc.** F13 fixed only `PATTERN-daemon-wakeups.md`. These comments still describe a pass as a process the dobby spawns:
   - `internal/beamcli/dobbydeps.go:387`, "Only the pass spawn starts its process in the prime's anchor"
   - `internal/beamcli/dobbydeps.go:2`, "the pass it spawns"

**Findings whose set I left unchecked**
- F4 and F6 are decision-class and held by the parent.
- F9: I did not search for sibling tests of the new `heldExits` path, such as a test of `starts.go:164` or `parked.go:118`, which also read `passesHeld`.
- F10: `heldExits` is kept for `spawn` only. I did not check whether the `starts.go:164` and `parked.go:118` holds lose an owed trigger the same way.

**Checked and consistent**
- The only caller of `passErrorText` is `dobbypass.go:60`, and the test is updated.
- `SetGateExemptAll` in `battencli/cancelcmd.go:223` serves a cancel verb, not a pass.

**Throwaway repositories created:** none.

**Tool calls (1)**
- One `Bash` call ran five greps: `exec.Command` on the batten and shed path, the gate writers, `passErrorText`, stale "spawned pass" docs, and `in_process` in docs. My context did not hold those repo-wide sets.
