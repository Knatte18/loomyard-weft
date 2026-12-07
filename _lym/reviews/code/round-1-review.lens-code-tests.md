```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each critical behaviour the diff adds or fixes, I looked for the test that would fail if it broke.

**Per critical behaviour, the test that pins it**

1. **A draft released while offers are planned is dropped as the offer is mailed, for a lone task and for a project's last draft member.** Pinned by `TestModule_MailsTheOrchNothingForAReleasedDraftOrAnAgentWaitingOnItsAnswer` (`internal/autonomyengine/module_test.go:263-279`). `onLevel` releases the draft during planning. Without the second read in `offer`, the draft-offer would reach the orch and the test would fail.
2. **A held-turn notice of an agent waiting after a relayed answer is batched, not mailed, within the bound, and recorded as a batched hub event.** Pinned by the same test, at `module_test.go:282-311`, with the notice program-signed by `ly:LOOM`.
3. **A notice still batched when the bound passes goes to the orch.** Pinned by the same test at `module_test.go:312-313`: after 61 minutes, `forwardOf("[autonomy] run-post p: ")` must find it. A break here would lose the agent's held state for good.
4. **`HeldNoticeAgent` reads the strand that `holdNotice` writes.** Pinned only indirectly:
   - `internal/shuttleengine/hold_test.go:120-123` pins the notice sentence literally.
   - `module_test.go:519-523` parses a hand-written copy of that sentence.
   - Both builders share the `heldAgentOpen`/`heldAgentClose` constants, so a format change fails one test or the other. No finding.
5. **The quiet notice of an idle episode the nudge takes goes to no piecer.** Pinned by the assertion added to `TestPiecer_TheDobbyNudgesTheAgentBeforeAPiecerTakesAnIdleStall` (`internal/dobbyengine/piecer_test.go:183-185`): no piecer at the 46-minute probe.
6. **The quiet notice still goes (to a piecer, the batch or the orch) where the nudge will not take the idle stall.** No test pins this. It covers a declared wait, no agent read, unwired nudge seams, and a level below full. The idle stall never opens or is never nudged in those cases, so wrongly suppressing the notice would leave a stalled run with no notice and no chase. The existing quiet-notice rows (`runnotice_test.go:215-379`) run without the knock-off Level and Nudge seams wired. So they pass whatever `nudgeTakesIdle`'s level, agent and declared-wait checks decide, since its first guard returns false on nil seams. → Finding 1.
7. **An agent's own post or question ends its wait and drops the batched notice.** No test. If this broke, later notices would arrive up to the bound late, but nothing is lost or corrupted. Not critical, no finding.
8. **A wait starts from the answerer's relay (`relayAnswer`) as well as the orch's.** No test. If this broke, notices would reach the orch as before. Not critical, no finding.
9. **A wait is dropped when its run leaves the dobby.** No test. A record entry would linger, and the bound prunes it. Not critical, no finding.

Narrow tests: none. The new autonomy test is the one broad test the entry's fourth Work bullet asks for, covering both behaviours. The dobby change adds an assertion to an existing broad table test rather than a new test.

**Findings**

1. **MEDIUM, class `design`.** Location: `internal/dobbyengine/runnotice.go:282` (`nudgeTakesIdle`, `internal/dobbyengine/nudge.go:69-80`).
   - Summary: no test pins that a quiet notice at full still goes to a piecer, the batch or the orch when the nudge will not take its idle stall. Those cases are a declared wait, an empty `activity.agent`, or a nudge seam left nil.
   - If the guard broke, the run's only stall signal would disappear, with no idle stall opened to replace it.
   - Evidence: the only full-level quiet-notice path under test is the nudge-takes case (`piecer_test.go:166-185`). The quiet rows of `runnotice_test.go` (`:215`, `:252`, `:275`, `:284`, `:294`, `:379`) run without the knock-off Level and Nudge seams.
   - Fix: add one row to `TestPiecer_TheDobbyNudgesTheAgentBeforeAPiecerTakesAnIdleStall` or `TestPiecer_RunNotice` that sets the run's row in `KnockOff.AwaitRows` (or leaves `Nudge` nil) at full, and asserts that the quiet notice starts a piecer.

**Tool calls**

1. grep for `HeldNoticeAgent`, `holdNotice` and the held sentence in tests, and the piecer test list: the context lacked which tests pin the notice format and the quiet-notice path.
2. read `hold_test.go:95-140` and `piecer_test.go:101-330`: the context lacked the bodies of the tests the diff extends or relies on.
3. grep for full-level and quiet-notice rows across `runnotice_test.go`, `piecer_test.go` and `knockoff_test.go`, plus `piecer_test.go:180-230`: to find whether any row covers a quiet notice the nudge does not take.
4. read `piecer_test.go:400-470`: to check whether the other full-level piecer table covers a quiet notice without nudge seams.

I created no throwaway repository.
