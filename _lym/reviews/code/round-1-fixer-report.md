---
dispositions:
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

## Changes

- F2 (`a2e3053e9`): `askEndRows` now puts a `lym` wrapper on PATH that records its arguments and runs the binary `lymbin.Build` returns.
  The test no longer calls `RecordAskEnd` itself.
  The wrapper runs the binary from the row's temporary `HOME`, so the verb sees no repository.
  - The reviewer's unverified points: the built `lym` needs nothing beyond `PATH`, though the row sets `HOME` to its own directory;
    the gate reported no cost finding.
  - Red-check: with `hookAskEnd` returning before `RecordAskEnd`, the `AskEnd` row of `TestHookCommands_RunUnderTheirShell`
    failed at step 7 (`session state = asking; want busy`).
    A broken hook command was not checked apart from this.
- F3 (`d5825b0c7`): the two elicitation dialog notifications now carry the call `elicitationCall`,
  and `elicitation_response` reads as its ask end, with the payload's `agent_id`.
  `permission_prompt` still names no call.
  The `Call` and `SessionSignalAskEnd` comments and `claudeengine/doc.go` say so.
  - The reviewer's unverified point stands: no `Notification` payload is captured, so `agent_id` on both lines is not verified.
    Claude Code's hook reference, read this round, shows no `agent_id` in its `Notification` input,
    and says `elicitation_response` fires when the response is sent back to the server.
  - Red-check: with `elicitationCall` empty, the three elicitation rows of `TestParseSessionSignals` failed.
    With an ask end removing the later asks too, the new `TestSessionFold` row for a dialog beside a call's ask failed.
- F5 (`d5825b0c7`): `openAsk` keeps its signal's time, asks match on agent and call,
  and an interrupt drops every ask not newer than it.
  `derivedIsAskReleasedBy` is deleted: an asking state with no open ask left covers its cases.
  - The reviewer's unverified point, whether `PostToolBatch` fires for an interrupted batch, was not checked;
    the fix holds either way.
  - Red-check: without the drop, the two new `TestSessionFold` rows and the existing row
    `an interrupt marker past an ask turns it into idle-stalled` failed.
- F6 (`d5825b0c7`, `7273484f8`): an idle notice after an ask end in a running turn reads unknown with a contradiction,
  except in an interrupted turn (from the self-check).
  - Red-check: without the ask-end clause, the row `an idle notice after an ask's end in a running turn` failed.
    Without the interrupt guard, the row `... leaves an interrupted turn stalled on the interrupt` failed.
- F7 (`025419ba2`): `shuttleengine/doc.go` says what a session reads as once its asks have ended.
- `_lym/landing/summary.md`: updated for F3, F5 and F6, and validated.
  It is edited and not committed by this session.

## Self-check

- fix-code-consistency, LOW, change description stale: fixed.
- fix-code-correctness, LOW, an interrupted turn reads as a contradiction after an ask end: fixed.
- fix-proposal, LOW, the same case: fixed, as one with the line above.

## Disputed

## Deferred

## Handed to the parent

## Rulings
