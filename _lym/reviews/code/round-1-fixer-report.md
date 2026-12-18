---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed sentence says the lines to the orch name waiting issues by count, but the unfinished-report dobby line still names every listed issue through `record.Numbers()` (internal/dobbyengine/intake.go:247). The sentence written covers only the places where a line names issues as waiting."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The sentence is in contracts/orchrole/role-intake.md, not the autonomy kind text. The repository's `TestJobTexts_NoNewRepeatedLine` refuses the same line in both, the kind text already names the role text as the orch's part, and the role text also covers the relayed dobby line."
  - id: F6
    disposition: fixed
---

## What changed

- F1 (`17768d108`): `intakeStart` tests every untrusted open issue no entry records against `FloodThreshold`, and a flood prints the first of those.
  The doc comment, `internal/boardcli/doc.go`, the command help and `_lym/landing/summary.md` say so.
- F2, F3, F6 (`cdd5a8937`): `Prompt` writes one line per trusted issue and one line naming the waiting ones through `WaitingSummary`.
  The intake stencil no longer asks for a `waiting` report line.
  `internal/intakeagent/doc.go` and `docs/overview.md` agree.
- F4 (`78c12067c`): a refused start whose output carries a left-out list clears the flood mark.
- F5 (`c75850be3`, moved by `de625d147`): the orch is told how to report issues named only by count.
- Self-check (`de625d147`, `b45ce7949`, `76ab9f956`): the S1 to S4 fixes below.

The F2 premise marked unverified was read: `internal/intakeagent/agent_test.go` pinned `- #12\n- #14`, with #14 untrusted, and now pins the new lines.

Red checks, each with the covered code broken and then restored, with a clean `git status`:

- `TestIntakeStart_FloodOfWaitingIssuesStartsNoAgent` (F1), with the threshold testing the unnamed issues: failed at the 21-untrusted, one-named case.
- `TestStart_LaunchesTheAgentAndRecordsIt` (F2), with every issue written per line: failed with the prompt lacking the waiting line.
- `TestModule_CarriesTheBoardPathAtFull` (F4), with the mark not cleared: failed with 11 mails where 12 are wanted.

## Self-check

All three forks returned a report.

- S1, fix-code-consistency, LOW (`role-intake.md` had no step for issues named by count): fixed.
- S2, fix-code-consistency, LOW (`role-intake.md` omitted the flood from the timer's reports): fixed.
- S3, fix-code-consistency, LOW (`docs/overview.md` did not say that named issues count toward a flood): fixed.
- S4, fix-code-correctness, fix-code-consistency and fix-proposal, LOW (stale `Waiting` field comment in `internal/autonomyengine/intake.go`): fixed.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
