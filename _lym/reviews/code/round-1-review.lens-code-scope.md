```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing the diff's changes to the amended board entry's goal points and its added entry.

**Decisions and the changes that build them**
- **G1, Goal/Idea:** "Find what makes them fail under the landing gate's load, such as a timeout, a shared resource or a race." Built by C1 and C2. The commit's `Root-Cause:` trailer names the race: the pane's session leader exits while the `setsid ... &` child is still in its foreground process group.
- **G2, Goal/Idea:** "make them hold on the first run." Built by C1 and C2.
- **A1, Added after Discussion (parent):** "No test seam: the TestArea hangup race is a scheduling race inside the test." It accepts a test-only fix in e5cf2b93a with no red-first test. Built by C1 and C2: the whole diff is in `internal/areacli/area_test.go` and adds no red-first test, as A1 allows.

**Changes and the decisions they trace to**
- **C1, helper:** the new `detached int` field on `areaRig` (`area_test.go:65`) and the new `detachFromPane` (`area_test.go:175-184`). Traces to G1, G2 and A1. The field is forced by the helper, which uses it for unique stems.
- **C2, call sites:** five `rig.pane(t, "setsid ... &")` starts become `detachFromPane` calls, at `area_test.go:948`, `:970`, `:1017`, `:1101` and `:1370`. Traces to G1, G2 and A1.

Every change traces to a decision and every decision has a change, so this lens has no findings.

Tool calls: none.
