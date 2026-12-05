```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the F1 test change and the F2 doc edits through the correctness lens.

Findings: no findings.

What I traced:
- **`resolvedCarried`**: it is declared with `:=` beside the existing `err` in the subtest scope, so it compiles. The fixer's `go vet` of `./internal/areacli` also passed.
- **Supervisor control**: `spawnSupervisor` (`internal/areacli/start.go:259-265`) sets `cmd.ExtraFiles` to the release pipe only. The carried file reaches the supervisor only because Go's `exec` does not close inherited non-close-on-exec descriptors. The review states this holds, and the subtest holds no other path for it. I did not run it.
- **Positive control**: the supervisor is outside the area and is never restricted, so it should keep the descriptor. The control then errors if `/proc/<supervisor>/fd` has no link equal to `resolvedCarried`.
- **Inside-the-area loop**: `descendants` returns `found[1:]`, which excludes the supervisor, so the control and the loop check different processes. The `descriptors, err :=` redeclaration in the loop body is legal because `descriptors` is new. A link that disappears between the glob and the read is skipped, and any other read error is reported. A `Glob` error is `t.Fatal`.
- **Defect in place**: with `closeInheritedDescriptors` removed, the launcher inherits the descriptor and holds it inside the area. The loop then reports it, now compared against the resolved path, which matches the kernel's link text.
- **F2**: the doc and overview edits are text only. The line-length lint passed after the fixer split the `doc.go` sentence.

Unverified, not a finding: `TestArea` skipped on the farm host (Landlock ABI 3), so neither the new control nor the red-check ran. If the kernel refuses `readlink` on the supervisor's `/proc/<pid>/fd`, say because the supervisor is non-dumpable, `Glob` returns no entries and the control fails falsely. A tier-2 run on an ABI 9 host would settle both.

Tool calls (1):
1. Bash: read `internal/areacli/start.go:235-290` and the `supervisorPID` and `descendants` helpers in `area_test.go`, because my context lacked what `spawnSupervisor` passes to the supervisor and what `descendants` returns.

No throwaway repositories created.
