```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I mapped each change in the diff to the Goal points in the decision record.

**Goal points** (the record has no `## Decisions` headings and no `Added after Discussion` entries):

- **G1:** `ProcessAlive` reads an unreaped (zombie) holder as live. The fix asked for is "check `proc.IsRunning` in place of `proc.IsAlive`" (decision-record.md:4-12).
- **G2:** the Windows paragraph. `proc.StartTime` returns "" on Windows, so a recycled pid reads as the dead holder (decision-record.md:10).

**Changes in the diff, traced:**

- **C1:** `internal/parentlock/store.go` replaces `proc.IsAlive` with `proc.IsRunning` in `ProcessAlive` and rewrites its doc comment to match (diff lines 88-95). It traces to G1, and it is the one-line fix the Goal names.
- **C2:** `internal/parentlock/doc.go` rewords the Liveness section to "the pid runs" and adds the sentence saying an unreaped owner is not alive (diff lines 9-11). C1 forces it, because the package doc's liveness rule would otherwise be out of date.
- **C3:** `internal/parentlock/processalive_linux_test.go` is new. It is a regression test that a zombie holder reads as dead through `ProcessAlive` (diff lines 15-79). C1 forces it as the regression test for the bug fix.

**Goal points, built:**

- **G1:** built by C1, with C2 and C3 forced by it.
- **G2:** no change builds it. My verdict is that this is not a scope gap.
  - The Goal states the Windows behaviour as a fact in its problem description. Its only fix instruction is "Fix in one line: check `proc.IsRunning` in place of `proc.IsAlive`", and that is a Linux zombie fix. Nothing in the Goal asks for a Windows change.
  - `proc_windows.go:55-57` shows `IsRunning` is the same as `IsAlive` on Windows, so C1 leaves Windows behaviour unchanged. It does not make the Windows case worse.
  - The change description says Windows is left as it is, with a reason: a fix there needs a recorded creation time, which changes the record format.
  - No commit trailer or ruling covers it, but none is needed, because the Goal does not ask for it.

**Findings:** none. Every change traces to G1 or is forced by it. No Goal point that asks for a change is left unbuilt.

**Tool calls:** none. My context already held the diff, the decision record, the commit message, the change description and `proc_windows.go`.

**Throwaway repositories created:** none.
