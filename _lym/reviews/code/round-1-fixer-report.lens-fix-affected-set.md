```yaml
lens: fix-affected-set
outcome: reported
```

Lens fix-affected-set: no findings.

I re-ran the searches behind the set-based findings and found no member the fix missed.

- **F2, `set-option` targets:**
  - No `set-option` or `show-options` call in `internal/reedengine` is left with a bare `=&lt;name&gt;` session target. Every `=` + name site found in the package ends in `:`.
  - Those sites are `bindings_integration_test.go:140`, `bindings_integration_test.go:359`, `follow_test.go:26` and `lifecycle_test.go:178-180`.
- **F8, stale headers:** the `execHook seam` headers are in `generation_test.go`, `buttonclick_test.go`, `attach_test.go`, `windowsize_test.go`, `follow_test.go`, `overlay_test.go`, `remotecontrol_test.go` and `switch_test.go`. They describe cases that still run on the fake, and the search found none that claims a moved case. The phrase "create and heal" no longer appears in any test file.
- **F8, "One cold session serves every step":** `strandops_integration_test.go:6` and `windoworder_integration_test.go:5` still carry the unqualified line. The review named neither file, and I did not read them to see whether newer shared-server tests live there.
- **F1, `kill-server` sites:**
  - Other `kill-server` calls are at `attachgeometry_integration_test.go:260`, `ownwindow_integration_test.go:247` and `revive_integration_test.go:108`.
  - The review's premise is a listing straight after the kill. I did not read what follows these calls, so I did not check them.
  - `overlay_integration_test.go:56` already waits, and the fixer added the wait at `serverpanes_integration_test.go:325`.
- **F7:** no reference to the deleted `TestOpenWindow_WithNoSessionCreatesNothing` remains in the tree.

Calls made, none creating a throwaway repository:
1. `grep` for `set-option`/`show-options` with a session target, to cover F2's set of sites; the context held only `windoworder.go`.
2. `grep` for stale header phrases across `*_test.go`, to cover F8's header set beyond the six files the review read.
3. `grep` for `kill-server` in `*_test.go`, plus a search for the deleted test name, to cover F1's set and F7's leftover references.
