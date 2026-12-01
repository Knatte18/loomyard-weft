```yaml
lens: fix-code-correctness
outcome: reported
```

No findings.

I covered each changed site (task: fix-code-correctness lens):
- **F1, F5, F6 (`holdHeavyTree` calls):**
  - `hold` skips a test that is already a holder or sits inside one. The later `rig.call`, `f.gate` and `newFarmRig` calls in those tests therefore take no further units.
  - F6 holds `2*farmTreeUnits`, which is 4 of the 6 available (`heavytree_test.go:17-19`). It cannot wait forever, and the drains rows are subtests of the holder, so `newFarmRig` takes nothing there.
  - F1 takes its unit before `time.Now()`, so the minute bound no longer covers the wait.
- **F7:** The format string now has four verbs (`%+v`, `%s`, `%q`, `%s`) and four arguments. `stderr` is in scope, since line 249 and line 254 already use it.
- **F8:** The new loop has the same 30 s deadline, 10 ms tick and body as `eventually`. It checks the condition first, so a timeout reports `last`. A `t.Fatalf` inside `satisfied` still ends the test. `status` and `last` keep their semantics, and the signature is unchanged.
- **F9:** This is a doc-only change.

None of the fixes added or changed an assertion, so no red-check applies.

Tool calls:
1. `grep` on `heavytree_test.go`, to find the unit constants. My context lacked that file.
2. `Read` of `heavytree_test.go`, to check how `hold` handles nested holders and the 6-unit cap. The file was not in my context.
