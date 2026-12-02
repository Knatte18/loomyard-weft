```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. I checked the diff's tests against its critical behaviours, test economy and PATTERN-test-stand-ins.

**Per critical behaviour, the test that pins it**

1. **The agent starts over the trusted issues alone.** `TestIntakeStep_UnderFull` (intake_test.go, diff 006 lines 723–728) asserts the record holds `#1` alone.
   - That only holds for a hand-written `Untrusted` flag.
   - No test covers beamcli's real mapping from `read.Untrusted` to `ListedIssue.Untrusted` (diff 003 lines 103–128). Finding F2.
2. **One listing and one agent per interval.** Pinned by `TestIntakeStep_UnderFull` (diff 006 lines 757–760).
3. **The `[dobby intake]` notice goes out before the record clears, so a failed post is retried.** None: the harness `Post` never fails (diff 006 lines 634–637). Finding F3.
4. **A note enters the seen set, or is recorded as listed due, only after the post succeeds.** None, for the same reason. Finding F3.
5. **The first triage holds every bug note, and a held note never comes due.** Pinned by `TestIntakeStep_UnderFull`: `old-note` is never listed, including at 25h (diff 006 lines 748–752, 766).
6. **Full-since and full-left times: a dip holds what was filed below full and lists what was filed before it.** Pinned by `TestIntakeStep_HoldsWhatFullCannotVouchFor/PrimeDip`.
7. **Gap rule: a note filed while the dobby was down is held.** None that would fail if the rule broke. Finding F1.
8. **Rule for a note that was no bug note at the last tick.** None. Not critical on its own, so no finding.
9. **A note past `beam.triage_wait_h` is listed due once.** Pinned by `TestIntakeStep_UnderFull` (diff 006 lines 762–768).
10. **Below full: no listing and no triage, yet a verb-started agent is concluded.** Pinned by `TestIntakeStep_BelowFullConcludesOnly`.
11. **Failed issues recorded in `State.Intake.Failed`, left out of later listings and pruned once closed.** None. It is not critical as the rubric defines it, but it is covered by the merge proposed in F4.
12. **Config minimums.** Pinned by rows in the existing `TestLoadConfig` table (config_test.go).
13. **The README intake row.** Pinned by `TestRenderToDisk_ShowsTheIntakeRow`, which the acceptance criteria ask for.

**Findings**

- **F0. BLOCKING · design · `internal/dobbyengine/intake_test.go` (the harness, `daemonOver`).**
  The new tests hand-write stand-ins for other repository modules, which PATTERN-test-stand-ins forbids.
  - The listing (`List` → hand-written `[]intakeagent.ListedIssue`) stands in for beamcli and hubissues.
  - The notes (`Notes` → hand-written `NoteView`s) stand in for beamcli and boardengine.
  - `Level` stands in for hubgeom, and `Post` for orchcli.
  - The acceptance criteria ask for "recorded GitHub answers", and the repository has the `internal/testkit/ghrec` kit for them, which `internal/boardcli/intake_test.go` already uses. The dobby test uses no recording.
  - Evidence: diff 006 lines 530–532 (the file header names these seams as stand-ins), 617–637 (the seams), 718 and 736 (the issue listings); PATTERN-test-stand-ins.md lines 16–20 and 85.
  - Fix: drive the listing through the real `unrecordedOpenIssues`/hubissues over ghrec recordings, and the notes through the real board, or move the test to where those modules are real.
- **F1. MEDIUM · design · `TestIntakeStep_HoldsWhatFullCannotVouchFor/OutageBelowFull` (diff 006 lines 807–826).** The subtest passes with the gap rule deleted.
  - `while-down` (created minute 10) is held by the full-since/full-left rule anyway:
    - at minute 30, `FullLeft` is set to minute 1;
    - at minute 31, `FullSince` is set to minute 31;
    - minute 10 falls in [1, 31).
  - So the gap rule F21 adds (triage.go `gap`, diff 007 line 229) has no test that fails if it breaks.
  - The case only the gap rule catches is an outage with the prime at full throughout: no `FullSince` change, a note filed while the dobby was down, then a restart at full. That note is held only by the gap rule.
  - Fix: add that case as a row, for example a third subtest, asserting the note is held.
- **F2. MEDIUM · design · `internal/beamcli/dobbyintake.go` `unrecordedOpenIssues` and `bugNotes` (diff 003 lines 103–164).** No test covers them.
  - `unrecordedOpenIssues` carries the fresh read's trust verdict into the listing the agent starts over. If the `Untrusted` mapping breaks, an outsider's issue starts automatic intake.
  - `bugNotes` filters by the `bug` label, done status and the chain's level, and fails closed on an unread level.
  - No `_test.go` names `unrecordedOpenIssues`, `bugNotes` or `hubIntakeDeps` (grep found none).
  - The same fix as F0 covers this.
- **F3. MEDIUM · design · `internal/dobbyengine/intake_test.go` (the harness `Post`, diff 006 lines 634–637).** No test drives a failed post.
  - D4 requires that a failed `[dobby intake]` post leaves the record standing and is retried on the next tick, with the failed issues unrecorded.
  - D6 requires that a failed `[dobby triage]` post adds nothing to the seen or due sets.
  - Both guard against a lost notice and a corrupted triage record: a note marked seen but never listed. Reordering in `concludeIntake` (diff 006 lines 301–320) or `postTriage` (diff 007 lines 274–284) would go unnoticed.
  - Fix: let the harness fail `Post` once, and assert that the record still stands and the seen set is unchanged, then that the next tick posts.
- **F4. LOW · design · `TestReadIntakeOutcomes` (diff 006 lines 873–900).** This narrow test is of an unexported helper, `readIntakeOutcomes`, which the broad `TestIntakeStep_UnderFull` already drives.
  - PATTERN-test-speed's test economy says an unexported helper is tested through the surface that uses it.
  - Fix: fold its cases (folded, closed, failed, a line with no issue number) into the `done` report that `TestIntakeStep_UnderFull` writes, and assert them on the intake line.
  - With a failed line in that report, the same test can also pin that `State.Intake.Failed` records the issue and that the next listing leaves it out (behaviour 11).

No throwaway repositories were created.

Tool calls:
1. `ls internal/testkit`, plus greps for hubissues/ghrec use in tests, the `beammodes_test.go` test list and tests naming the beamcli intake functions. My context lacked whether a GitHub recording kit exists and whether the beamcli intake wiring has tests.
2. Grep of ghrec/creelfake use in `internal/boardcli/intake_test.go`, plus a listing of `internal/testkit/ghrec`. My context lacked how recorded GitHub answers are used in existing intake tests.
