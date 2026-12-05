```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the decision that asks for it.

**Per change**

- **C1. Research study record.** Covers `docs/research/README.md` and the preamble of `docs/research/platform/landlock-abi9-kernel-2026-11-30.md`. It traces to Goal point 1, "Run the probe … and record its result". The edit to both the preamble and the index entry is also required by `PATTERN-research-preamble`.
- **C2. TestArea's assumptions corrected** in `internal/areacli/area_test.go`. This covers:
  - `creel hubs` becomes `creel log`;
  - the supervisor-socket bind probe moves to a new socket beside it;
  - the creel directory gets a bind probe and a refused-write probe;
  - `strandName` reads the last line;
  - the gate config is written from a pane;
  - `gitIdentity` and the rig's `~/.gitconfig`;
  - the area file's `Write` grant covers the bare origins;
  - `creelDir` is read before `area stop`.

  It traces to Goal point 2, "Run every area test that skips below ABI 9 … see none skip for the kernel". It also traces to point 4, "Fix every fault the runs show", for the faults that sat in the test. The added entry "Proof runs allowed" licenses running TestArea at tier2.
  - One sub-hunk traces to nothing: the credential-helper line changes `helper = \"` to `helper =\"`. Adding the `gitIdentity +` prefix was required; removing the space was not.
- **C3. The hub's creel daemon is started before an in-area Slack relay.** This covers `internal/slackcli/wiring.go` with its `doc.go`, `internal/creelcli/goclient.go` with its `doc.go`, and `internal/creelengine/client.go`. It traces to Goal point 4, "Fix every fault the runs show, each with a test that failed before the fix". The named failing test is `TestArea/AwayFromAPaneSetsPresenceThroughTheSupervisor`. The fix contradicts the added entry "Landlock only in a child process", which says: "Fixes stay within the Stage 1 area code in internal/areaengine and internal/areacli." See finding 1.

**Per decision**

- **Goal 1, run the probe and record its result:** C1.
- **Goal 2, run every area test that skips below ABI 9 through the gate's tiers:** C2.
  - TestArea runs at tier2.
  - TestAreaEngineSessions at tier3 now skips only for unset login variables, not for the kernel; the change description says so.
  - The refusal subtest in `internal/areacli/cli_test.go` skips above ABI 9, not below.
  - No other ABI-gated test exists outside `internal/areacli` and `internal/areaengine`. `kernel_test.go` is tier0 and not kernel-gated.
- **Goal 3, boot an area by hand with `lym area start`:** no change, and none is needed. The added entry "Proof runs allowed" replaces it ("the by-hand area start on the live LYMHUB hub is skipped and left to the operator"), and the change description records the skip.
- **Goal 4, fix every fault the runs show, each with a test that failed before:** C3 fixes the product fault and C2 fixes the test's own faults.
- **Goal 5, stop and ask if the probe differs from the design:** no change needed. The probe agreed with the design, per C1 and the commit `466bf7cbf`.
- **Added entry "Proof runs allowed":** C2 and C1. The diff does not run `lym area start` on the live hub.
- **Added entry "Landlock only in a child process":** C2 is consistent with it. The test's areas and the probe restrict only child processes, and the diff adds no restriction to the test process. C3 breaks the entry's clause "Fixes stay within the Stage 1 area code in internal/areaengine and internal/areacli" (finding 1).

**Findings**

1. **MEDIUM, decision.** Location: `internal/slackcli/wiring.go:165`, with `internal/creelcli/goclient.go:68` and `internal/creelengine/client.go:144`.
   - Summary: the product-fault fix lands in `slackcli`, `creelcli` and `creelengine`. The added entry "Landlock only in a child process" says fixes stay within `internal/areaengine` and `internal/areacli`.
   - No `Pattern-Departure:` trailer and no added entry licenses this. The change description presents the fix without naming the departure.
   - Reverting it is no sound fix. The fault sits in the in-area `lym slack start` and `lym slack away` verbs. The supervisor in `areaengine` runs outside the area, and `hubgeom.RefuseSpawnOutsideArea` forbids it from starting the daemon (`internal/creelcli/spawn.go:64`). Fixing it inside the two licensed packages would also leave Goal point 4 unmet.
   - Fix text: leave the code in place and defer the finding to the run's parent. The parent rules whether the entry's package limit covers this fix, or files the ruling as a board note.
   - Evidence: `_lym/discussion/decision-record.md`, "Added after Discussion (parent, 2026-12-05): Landlock only in a child process"; diff pieces `004`, `005` and `006`.
2. **NIT, scope.** Location: `internal/areacli/area_test.go:950`.
   - Summary: the credential-helper line drops the space after `=`, changing `helper = \"` to `helper =\"`. No decision asks for this, and the required `gitIdentity +` prefix does not need it. It is an unrelated edit inside a traced hunk.
   - Evidence: diff piece `003`, hunk `@@ -929,8 +946,8 @@`.

No throwaway repositories were created. No tool calls were made; the inherited context held everything this lens needed.
