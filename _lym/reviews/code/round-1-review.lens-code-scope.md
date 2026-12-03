```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the goal points of the decision record, and each goal point back to the changes that build it.

**Per decision**

- **G1: "Find the timing the subtest depends on and make it deterministic."** This is the one goal point under `## Goal`. The record has no `Added after Discussion` entries.
  - C1 builds it: the subtest now decodes the resume envelope from stdout alone. The archived failures (seedchild-named-module-overrides `verify-6.log:42074`) show that a stderr WARN line printed before the stdout envelope broke the decode. Whether that line appears depends on the host and on process timing.
  - C2 and C3 support C1.

**Per change**

- **C1** `internal/loomcli/smoke_recordseedresume_test.go:100-129`: `runVerb` returns stdout and stderr apart, the envelope is decoded from stdout, and stderr appears only in failure messages. Traces to G1.
- **C2** `internal/testkit/lymbin/lymbin.go:168-224`: adds `RunWithEnvSplit`, and moves `runUntilDone` onto a shared `runInto`. This is forced by C1, which needs a runner that splits the streams; `lymbin` held only combined runners at the base. Moving `runUntilDone` onto the shared runner avoids a second copy of the group-kill, timeout and exit-code logic, so it belongs to C2.
- **C3** `internal/testkit/lymbin/lymbin_integration_test.go:25-38, 184-214`: the echo role now writes a stderr line, the environment test is renamed, the combined runners are asserted to return stderr before stdout, and a `RunWithEnvSplit` assertion is added. This is forced by C2. The new function needs a test, and the refactor changes how the combined runners collect output, so the test that already covers them pins the stream order.
- **C4** commit `24c8626c5`, "fix: break the new comments at sentence ends": rewraps the comments that C1 to C3 added. Forced by those changes.

**Findings**

None. Every change traces to G1 or is forced by a change that does, and G1 is built by C1. No `Pattern-Departure:` trailer was needed.

**Tool calls**

None. My context already held the diff, the record, the commit log and the failure evidence.

**Throwaway repositories created**

None.
