## Goal

```markdown
## Seen

In the Snake trial (`snake-goal-trial`), 2026-12-26, a permission dialog in the agent of `snake-hidden-screen` ended at 16:45:29 UTC, denied by Claude Code after it timed out.
The agent worked on at once, but its session state read asking from 16:43:29 until its turn ended at 16:46:27.
A sender or a watcher then takes a working agent for one that waits on a person.

## Cause

The `PermissionRequest` hook makes an ask signal (`internal/shuttleengine/claudeengine/signals.go`), and nothing releases it when the call ends.
Only a turn start, a turn end or an interrupt does (`internal/shuttleengine/sessionstate.go`).

## Idea

Release the ask when the call it belongs to ends, allowed, denied or timed out, and when the agent makes its next call.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - denied-call-ask-waits-for-batch-end (class consistency, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling parent-ebdb39 -->
- Ruled by parent on 2026-12-26, on finding F1: The run has its parent's leave for one tier3 run of TestSmokeTurnsHookCapture, to record the corpus case hook-capture again, as PATTERN-test-stand-ins asks. First create a directory under the worktree's .scratch and pass its absolute path: LYM_TURN_KEEP_DIR=<path> lym gate test --tier 3 ./internal/shuttlecli -- -run '^TestSmokeTurnsHookCapture$'. Judge the recording by the test's own result; report a package failure caused by a mail daemon still alive at the end, and do not run again for it. Promote the kept files into internal/shuttleengine/claudeengine/testdata/corpus/hook-capture with ids and paths scrubbed as before, update case.yaml and the hook-capture row of TestParseSessionSignals, and correct the sentence in the change's summary that says the case was not replaced. Keep the kept files until the run has landed. If the test itself fails, ask the parent before a second run.
<!-- /lym:ruling parent-ebdb39 -->

<!-- lym:ruling parent-d5cb07 -->
- Ruled by parent on 2026-12-26, on finding F4: Accept the gap: the ask of a denied or timed-out call that shares its batch with a call still running stands until the batch ends. No hook marks the end of one denied call, and the gap only makes a session read asking too long, never hides a waiting dialog. Build no second source for the denial. Correct the Hooks section of internal/shuttleengine/claudeengine/doc.go, which says an ask ends when its call ends whether allowed, denied or timed out, so it states this case.
<!-- /lym:ruling parent-d5cb07 -->
