```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I mapped each change in the diff to the decision that asks for it, and each decision to the changes that build it.

**Decisions (the board entry's `## Goal` and its `Added after Discussion` entries)**
- G1: a non-root farm server passes its start probe on a machine that allows unprivileged user namespaces, as septim does.
  - No change builds it.
  - The entry A1 replaces it with "No other fix in this run", and A1 wins where the two differ. So this is no finding.
- G2: a test reproduces the failing start before the fix and passes after it.
  - A1 replaces it: the failure does not reproduce on this host, so no test fails before the fix.
  - Change C4 keeps the row that A1 names. So this is no finding.
- G3: no root and no setcap on the farm machine.
  - The diff adds neither, so it holds.
  - Change C4 runs its probe row with no capability at all.
- A1 (No test seam, parent, 2026-12-06): report the nested start's error beside the fallback's, keep the TestStartProbes row as a passing guard, and ship no other fix.
  - Changes C1 to C6 build it, as mapped below.

**Changes**
- C1, `internal/farmserve/launch.go:115-131`: `startInNamespaces` returns an error that names and wraps both starts' errors. Its doc comment describes this.
  - Traces to A1, which asks for exactly this.
- C2, `internal/farmserve/doc.go:271`: the package doc gains "A start that fails there too reports both starts' errors."
  - Forced by C1: this paragraph of the package doc describes how the fallback behaves.
- C3, `internal/farmserve/export_test.go:14-16` and the new `internal/farmserve/launch_test.go`: the `StartInNamespaces` export and `TestStartInNamespaces`.
  - Forced by C1: they are its test.
- C4, `internal/farmserve/probe_integration_linux_test.go:99-146`: the `SeptimsSetupPassesForAServerWithNoCapability` row and the `unprivileged` field.
  - Traces to A1: "Keep the TestStartProbes row as a passing guard".
  - The record names the row as one that already exists. The commit order agrees: d59a5d239 added the row, and A1 was written after that.
- C5, `internal/testkit/lymbin/farm_linux.go:1-62`: `StartUnprivilegedFarm`, and `startFarmProcess` pulled out of `StartFarm`.
  - Forced by C4. The row needs a farm start with no capability.
  - PATTERN-test-isolation lets a test start a farm server only through lymbin's own start function, so the start had to be added to lymbin.
  - The helper is pulled out so the two starts share one body. That is the edit adding the second start needs, not new scope.
- C6, `PATTERN.md:71` and `pattern/PATTERN-test-isolation.md:191-197`: both now name `lymbin.StartUnprivilegedFarm` beside `lymbin.StartFarm`.
  - Forced by C5. Otherwise both rule documents would say a farm server starts "only through `lymbin.StartFarm`", which C4 now contradicts.

**Findings:** none. Every change either traces to A1 or is forced by a change that does. No decision that A1 leaves standing goes unbuilt.

I made no tool calls and created no throwaway repositories.
