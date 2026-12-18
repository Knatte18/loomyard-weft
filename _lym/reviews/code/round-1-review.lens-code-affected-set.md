```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change the diff makes, I checked everything that reads or describes it and whether the diff left that wrong.

**Per change: the affected set, covered or not**

- **`intakeagent.WaitingSummary` and `WaitingNamedFirst` (new).**
  - Readers: the dobby `waitingClause` (internal/dobbyengine/intake.go:259), `intakeStart` (internal/boardcli/intakestart.go:75), the module's `waitingLine` and `floodLine`, which get it through `waiting_summary`, and the command help (internal/boardcli/intake.go).
  - Tests: internal/dobbyengine/intake_test.go:320 still expects `#2`, which is unchanged for five or fewer, so it is covered. The over-five path runs only in internal/boardcli/intake_test.go (the 21 and 20 cases). The handler owns the exact boundary at five.
- **`intakeagent.FloodThreshold` and the flood branch of `intakeStart`.**
  - Covered: the command help, internal/boardcli/doc.go, contracts/orchrole/role-intake.md, contracts/stencils/autonomy/autonomy-kind-intake.md, docs/overview.md:570-572 and :1145, and internal/autonomyengine/doc.go.
  - Not covered: the Autonomy section of docs/overview.md (around :2712-2717) still says only that "the module mails the orch each new waiting issue once"; the flood line is missing. docs/overview.md:559 still says start "starts the intake agent, which triages every open issue". The flood text at :571 qualifies that, so it only half holds.
- **New output keys `"flood"` and `"waiting_summary"` of `lym board intake start`.**
  - Readers: the `intakeStart` struct in internal/autonomyengine/intake.go, the handover_test fake listing, and role-intake.md. Covered.
  - No other Go caller parses the verb's output. I grepped `intakeStart`: the only other hits are dobbyengine tests that run the verb name, not its keys.
- **`"waiting"` is truncated to the first five during a flood.** Its one Go reader, `mailWaiting`, is never reached on the flood path. role-intake.md says so. Covered.
- **`ReadOpenIssues` fetches no comments for an untrusted author.**
  - Callers: `intakeStart` uses only `Number` and `Untrusted`. `strandListing` (internal/boardcli/intake.go:374-402) returns reads only for trusted issues, so it uses none of those comments. Covered.
  - Tests: `TestReadOpenIssues_JudgesEachIssueApart` (internal/hubissues/hubissues_test.go:533) has a trusted author with a stranger's comment, so the comments are still fetched and its verdict holds. The new skip is pinned only through boardcli's `perIssueGets`.
  - The doc at internal/hubissues/hubissues.go:196 opens "reads every open issue with its comments fresh" and qualifies it on the next lines; internal/hubissues/doc.go:9 and :16 do the same. Covered.
- **The module's `runIntake` flood memory (`intakeMemory.Flood`) and the `mailWaiting` signature.** Only `runIntake` calls it, inside the package. internal/autonomyengine/doc.go is updated, and the handover_test fake and its expectations are updated. Covered.
- **The dobby `[dobby intake]` waiting clause.** internal/dobbyengine/doc.go is updated. Covered.
- **The intake agent's prompt (contracts/stencils/beam/beam-template-intake.md, `{{.issues}}`) and `lym board intake list --full`'s `"waiting"`.** The diff leaves both unchanged; both still list every waiting issue, at most 20. That makes the overview's new claim wrong (finding 1).
- **Rule documents.**
  - No PATTERN declared changes are listed, so nothing has to land.
  - PATTERN-code-conventions: the threshold is one named constant. Fits.
  - PATTERN-test-speed: the new tests use `tiergate.Require(t, 0)`. Fits.
  - Commit message: it carries a `Root-Cause:` trailer and no `Pattern-Departure:` trailer.

**Findings**

1. **MEDIUM, consistency.** docs/overview.md:570 and the commit message overclaim.
   - The overview says "Lines and listings name waiting issues by count and first numbers, never as a whole list." The commit says "Waiting issues are named by count and first numbers".
   - Below the flood threshold, `lym board intake start` still prints every waiting issue under `"waiting"` (internal/boardcli/intakestart.go:82 and :118) and every left-out issue under `"left_out"`, which has no bound.
   - The agent's prompt still lists each waiting issue (internal/intakeagent/agent.go:154 and beam-template-intake.md `{{.issues}}`), and `intake list --full` prints every one under `"waiting"` (internal/boardcli/intake.go:394-396).
   - The dobby line's "started at … over %s" uses `record.Numbers()`, which names every listed issue, waiting ones included (internal/dobbyengine/intake.go:247, internal/intakeagent/record.go:73).
2. **LOW, consistency.** The Autonomy section of docs/overview.md (around :2716-2717, "A listing that started no agent owes triage its line, and the module mails the orch each new waiting issue once.") describes the module's intake timer but leaves out the flood. A flood now mails one flood line, not each issue, and stops agent starts until no flood remains. internal/autonomyengine/doc.go was updated, but this section was not.
3. **LOW, consistency.** contracts/stencils/autonomy/autonomy-kind-intake.md:5-7 still tells the orch, for an issue the line names as waiting, to "Tell the operator its number, and import it … once the operator says it is vetted".
   - Lines now name only a count and the first five numbers: the dobby clause, the waiting line and the flood line.
   - The stencil gives no step for issues past the first five, whose numbers the orch never sees.
   - The new sentence (:4) covers the flood but not a summary of more than five.

Tool calls:
- grep of contracts, docs and internal for intake-start, `"waiting"` and vetting wording, Go callers of intake start, and ReadOpenIssues tests: to find which docs, stencils, callers and tests read the changed outputs, which the manifest did not list.
- sed of docs/overview.md :555-572 and :2705-2720, beam-template-intake.md :20-32, hubissues_test.go :525-560, the waiting lines of dobbyengine/intake_test.go, and the vet-issue stencil lines: to read those reader texts and assertions in full.

I created no throwaway repository.
