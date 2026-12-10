```yaml
lens: walkthrough
outcome: reported
```

Task: walkthrough lens. I ran each decision's mechanism on one concrete case and checked the end state against the decision's stated purpose.

**Decisions walked**
- D1, task 1's flows. Purpose not met for tasks 1 and 2: the 6 s bound reads `--- PASS` lines from "those calls", and D11 gives those calls to task 3 only. The overlap step's data source is also unnamed. Findings 2 and 6.
- D2, the critical kind "a landing pushed behind origin". Purpose not met: none of D4's four flows names a kept step for that kind, and D5's kept list does not either. Finding 3.
- D3, the give-up after repeated rebuilds, extracted to `internal/landingshed` and called from its old site. Purpose met.
- D4, the batch flow over its own template copy, adding no run and taking stencils from the cache. Purpose met for the mechanism. The test count it hands the reviewer is wrong. Finding 4.
- D5, split parent push flows over local origins. Purpose met: `HostOf` returns "" for a local path, and `Gate.Wait` returns at once on an empty host. The gitexec host gate is what calls it.
- D6, folding the hub events family and the records family. Purpose not met: the fold makes a serial broad test that cannot stay under the 1 s bound. Finding 1.
- D7, moving every stencil seed to the per-binary cache. Purpose not met for `start_driver_test.go` and `stencilpins_integration_test.go`. Finding 5.
- D8, the call-site count with the cap set to what the change leaves, run in task 3. Purpose met.
- D9, the four tier2 tests measured under D1. Purpose met.
- D10, task 1 updating the preamble outcome over its parent's text, status kept. Purpose met.
- D11, the Sketch filed as three chained tasks. Purpose met for the ordering. The split of D1 among tasks fails, per finding 2.

**Findings**

1. **BLOCKING, design.** Location: `_lym/discussion/decision-record.md`, D6, "one broad test per family" and "No serial top-level test runs longer than 1 s alone".
   - Most D6 families hold a test that calls `t.Setenv`, and Go refuses `t.Setenv` under a test that is parallel or has a parallel ancestor. So a folded family test that keeps such a step must run serially, and its steps add up past 1 s.
   - The study notes that a serial phase adds its whole length to the package time.
   - The support log says D6 "leaves the mechanism to Plan". That leaves a fact the 12 s tier1 figure rests on for Plan to find out.
   - Examples of such tests: `TestHubEvents_WritingVerbsRecordOneEventEach` and `TestNoticeSeams_StampTheNoticesTheyPost` (hub events), `TestApproveDiscussion_Real` and `TestSeedDiscussedRecord_Real` (records), `TestEntryLabels_ReadsTheRunsBoardEntryAtEachCall` and `TestWiredCommitStatus_FinishedRunEntry` (wiring).
   - Evidence: `internal/loomcli/hubevents_integration_test.go:55`, `discussionrecord_integration_test.go:58,141`, `entrylabels_integration_test.go:19`, `commitstatus_integration_test.go:26`, `prepush_skip_integration_test.go:78-97`, `pusher_integration_test.go:152`, `notifystamp_integration_test.go:135`. The `t.Parallel` grep found no call in the hub events or discussion record test files. The deferral is in `support-log.md`, Turn 5, "existing-paths 1".

2. **MEDIUM, consistency.** Location: `decision-record.md`, D11 against D1.
   - D11 has tasks 1 and 2 "hold D1's 6 s bound for the flows it writes".
   - D1 starts the bound from tests whose `--- PASS` line reads above 6 s "in those calls", meaning the three package calls per tier.
   - D11 gives "the package figures of D1" to task 3, so tasks 1 and 2 have no defined calls to read the bound from. The D1/D4/D5/D6 acceptance bullet has the same gap.
   - Evidence: D1's second paragraph and D11's list item 3 with the line after it.

3. **MEDIUM, design.** Location: `decision-record.md`, D2's third bullet, against D4's flows and D5's kept list.
   - The critical effect kind "a landing pushed behind origin" has no named kept step.
   - Its three sibling kinds each map to one: the parent lock released during the gate (batch), the dropped commit landed again (lone landing), and the file the restore refuses (failed batch).
   - D5's kept list names "the done writes" and "the owed chain" but not this kind. No acceptance criterion checks that D2's kinds each have a step.
   - Evidence: D2, D4 and D5 text. Only `ba53a2d4d`'s message mentions a case near it: "a done write that the board's origin refuses, which pushes nothing behind origin".

4. **MEDIUM, consistency.** Location: `decision-record.md`, D4's first line, "Every other phase of the sixteen tests", and the D2/D3/D4 acceptance bullet ("the sixteen queue and index-row tests").
   - The package holds 12 `TestFinalizeQueue_*` tests and 2 `TestFinalize_IndexRow*` tests, 14 in all. The study's "fourteen" counts both kinds together.
   - The reviewer's phase checklist is handed a wrong test set.
   - Evidence: the grep of `func TestFinalize` in `internal/loomcli`, and the study report's loomcli table, row "The fourteen `TestFinalizeQueue_*` and `TestFinalize_IndexRow*` tests".

5. **MEDIUM, design.** Location: `decision-record.md`, D7, "Every test that needs stencils takes them from the per-binary cache", and the D7 acceptance bullet "no test seeds stencils outside the per-binary cache".
   - The cache holds only the files one `stencilkit.SeedInto` writes.
   - `start_driver_test.go` (tier0) also seeds engine-block copies, which the cache does not hold.
   - `TestSeedAndCommitBootstrap_PinsStencilsOnTheFirstSeedOnly` tests the first seed itself, so it cannot take a cached copy.
   - The tier0 seeding in `halt_test.go` and `gatefixer_test.go` falls under "no test" as well. The end state D7 states cannot be reached as written.
   - Evidence: `internal/loomcli/hubfixture_helper_test.go:113-146`, `start_driver_test.go:122-123,324-325`, `stencilpins_integration_test.go:29-32`, `halt_test.go:58`, `gatefixer_test.go:51`.

6. **LOW, consistency.** Location: `decision-record.md`, D1, "as the study read them".
   - The overlap check needs each gate run's start and end, but the step names no source for them.
   - `lym gate report` lists each call's start only. The study's Method says "read from the hub's gate run records, by start and end time" without naming the reader.
   - Evidence: `lym gate report --help` output, and the study's Method bullet "Other gate runs".

**Tool calls**
- The `t.Setenv` sites in `internal/loomcli` and the tests that hold them: the manifest had only per-file counts, and finding 1 needs each test's name and tier.
- The production callers of `HostOf` and the host wait: the manifest had `HostOf` but not whether the push path reaches it, which D5's walk needed.
- `finalize_queue_integration_test.go:1115-1140` and the `t.Parallel` sites in the hub events, pusher and discussion record test files: the walk needed to know whether those tests run serially.

I created no throwaway repositories.
