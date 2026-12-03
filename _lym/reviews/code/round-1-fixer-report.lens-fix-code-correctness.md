```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code changes (the F2 test and the F3 error message) under the fix-code-correctness lens.

**F3, `refuseLocalWriteBeforeSeedChild`:**
- Input: the board fails to read. `ReadTasks` returns err, and `boardDir` is computed from `dirs.location.HubPath`.
- The error then reads `...: <err>; way forward: repair the hub board at <dir> so it reads, then retry`.
- It still returns non-nil, so it still refuses. Both callers (`editOne` and `setModule`) only call `err.Error()`, so no caller is affected.
- Minor: `fabriclayout.BoardDir(dirs.location.HubPath)` is computed twice, once in the `ReadTasks` call and once for `boardDir`. This is not a defect.

**F2, the editor-save step:**
- Refused rows (Worktree-Create, Seed-Child):
  - `dispatch` has `printOnly` false, no set or unset flags, and `terminal` true, so it reaches `editOne`.
  - `editOne` takes the `LayerLocal` case and calls `refuseLocalWriteBeforeSeedChild`, which returns the error. The exit code is 1 and the message contains "retry once the Seed-Child row is Done".
  - The editor stub never runs, so the file stays unchanged.
  - `layerFile` for `darn` with `layer == "local"` resolves to the local layer, the same as the `--set` path in the same step.
  - `out.Reset()` clears the buffer, so `assertJSONErrContains` parses only the new envelope.
  - The "past Seed-Child" row hits `continue` before the new code, so it is unaffected.
- Red-check: the fixer removed the guard in `editOne` and the test failed at line 837 with exit code 0. The test therefore fails with the defect in place.
- Using `terminal=true` means the real-terminal check is bypassed, which is correct for `dispatch`.
- `sync` is reused from the loop body. It is never called on the refused path.

**Commits:** The `doc.go` and `deps.go` edits are comments only. `go vet` and the gate passed for `configcli` and `battenshed` (633 tests, 0 failures).

No findings.

Tool calls made: none. The context already held every file in its changed form.
