```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each critical behaviour the diff adds, I name the test that would fail if it broke. Narrow tests one broad test could hold are findings too.

**Per critical behaviour, the test that pins it**

1. Every disallowed intake-strand write is refused and leaves `board.json` untouched: task creation, release, merge, fold into a task, import outside the listing, a gone record and a record naming another strand. `internal/boardengine/intakeguard_test.go` `TestIntakeStrandGuard` pins it.
2. The allowed strand writes pass: a new note naming a listed issue, a module-label add, an import as a new note and a fold into a note. `TestIntakeStrandGuard`'s first four rows pin it.
3. A type label added to an existing **note** is refused. **None.** The `TypeLabelAdd` row targets the task `existing` (finding T1).
4. `outsider_text` is set by an untrusted import, new or fold, by the operator. `TestOutsiderTextMark`, rows `UntrustedImportByTheOperator` and `UntrustedFoldByTheOperator`, pins it.
5. `outsider_text` is set on what the strand writes while its listing is mixed, and not under a trusted listing. `TestOutsiderTextMark`, rows `StrandOverAMixedListing*` and `StrandOverATrustedListing`, pins it.
6. A merge carries the mark to the kept entry. `TestOutsiderTextMark` `MergeCarriesTheMarkToTheKeptEntry` pins it.
7. No payload sets the mark. `TestOutsiderTextMark` `NoPayloadSetsTheMark` pins it.
8. The mark is sticky when a field change replays onto a moved origin. `internal/boardengine/replay_test.go` `TestFabricReplay`, row `ACommitThatSetsTheOutsiderMarkKeepsItOnAMovedOrigin`, pins it.
9. The mark is carried when an added entry replays onto an origin that added the same slug (`addEntry`'s new branch). **None** (finding T2).
10. A strand's list writes its verdicts before printing, and with an unwritable record prints no issue text. `internal/boardcli/intakestrand_test.go` `TestIntakeList_FromTheStrandShowsOnlyItsListingOnceVerdictsAreRecorded` pins it.
11. A strand's import writes its verdict into the record, and a late outsider comment marks the note. `TestIntakeImport_FromTheStrand` `OutsiderCommentAfterTheListingMarksTheNote` pins it.
12. A strand's import whose verdict write fails writes nothing to the board. **None** (finding T3).
13. A strand's import or close outside the listing is refused before any GitHub read. `TestIntakeImport_FromTheStrand` `OutsideTheListing` pins it.
14. The trust verdict counts an outsider author, an outsider comment or an unnamed author as untrusted, and a login that fails to read fails the read. `internal/hubissues/hubissues_test.go` `TestReadIssue_JudgesEveryAuthorAgainstTheTokenLogin` pins it. `TestReadOpenIssues_JudgesEachIssueApart` pins the verdict per issue of a mixed listing.
15. Verdicts stay set, ignore unlisted issues and are refused for a strand the record does not name. `internal/intakeagent/agent_test.go` `TestRecordVerdicts_SetsAndKeepsUntrusted` pins it.
16. One intake agent at a time: a live strand refuses a second start and a gone one is replaced. `TestStart_RefusesWhileTheRecordNamesALiveStrand` pins it.
17. Conclude clears the record, stops the strand and reads `done`. `TestConclude_StopsReadsAndClears` pins it.
18. The launch spec carries the intake role, config role, timeout and report path. `TestStart_LaunchesTheAgentAndRecordsIt` pins it. The parity producer `buildIntakeAgent` covers the role's launch parity.

**Findings**

- **T1.** Severity: MEDIUM. Class: design.
  - Location: `internal/boardengine/intakeguard_test.go:444`, the `TypeLabelAdd` row.
  - Summary: the row adds a type label to the **task** `existing`, so `judgeIntakeChange`'s "which is no note" branch would refuse it even if the type-label check were gone. The case D5 guards, a type label added to an existing note to steer it into triage, has no test that would fail.
  - Evidence: the row at `intakeguard_test.go:444` targets slug `existing`, seeded as `kind:task` at line 380. In `intakeguard.go`, judgeIntakeChange (diff 008 lines 297–317) allows a `labels` change on a note.
  - Fix: point the row at the note `idea`, labels `["bug","enhancement"]`.
- **T2.** Severity: MEDIUM. Class: design.
  - Location: `internal/boardengine/replay.go`, the new `addEntry` branch (diff 008 lines 597–611).
  - Summary: no test covers the mark carried when a local commit's added entry clashes with an entry origin added under the same slug. That branch drops the `outsider_text` clash and sets the mark on origin's entry. If it broke, the mark on outsider text would be lost silently, or a spurious loss reported.
  - Evidence: the only new `TestFabricReplay` row (`replay_test.go:258–271`) has the entry in base and parent, so it drives the `Change` path, not `addEntry`.
  - Fix: add a `TestFabricReplay` row with no base or parent entry, origin adding `a` unmarked and the commit adding `a` with `asOutsider`. It wants `got["a"].OutsiderText` set and no loss reported for `outsider_text`.
- **T3.** Severity: LOW. Class: design.
  - Location: `internal/boardcli/intake.go`, intakeImport's strand verdict write (diff 006 lines 376–380).
  - Summary: no test covers an import from the strand whose verdict write fails. D5 says such a read writes nothing. A break would land text on the board whose verdict the record lacks, so later strand notes go unmarked.
  - Evidence: `intakestrand_test.go` drives the unwritable record only through `intakeList` (lines 125–143).
  - Fix: fold an import call into the `UnwritableRecord` subtest and assert board.json is unchanged, rather than adding a test.
- **T4.** Severity: LOW. Class: consistency.
  - Location: `internal/intakeagent/agent_test.go:373`.
  - Summary: these are new assertions on the intake stencil's static prose, which the rubric's test economy forbids: `` `"into"` ``, `` `"completed":true` ``, `imported as a new note instead` and ``Its last line is `done`.``.
  - Evidence: the fragment list at `agent_test.go:373`. Only `- #12\n- #14`, `wantReport` and `ly:orch` come from filled markers.
  - Fix: drop the four prose fragments and keep the marker-filled ones. The rubric's Wording criteria check the stencil's wording by reading it.

No other narrow test the diff adds would merge into a broad one.

No tool calls made. No throwaway repository created.
