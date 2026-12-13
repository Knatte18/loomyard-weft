```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. Each function or branch the diff changes, the case I ran through it, and the verdict.

**Per function and branch**
1. `confirmPasted`, queued command with a landing source (compact or clear) and a box that reads empty. The first empty read sets `submitted`. Reads go on until the compact's session start shows (nil) or the window or read cap runs out (nil). The command is never retyped. Correct.
2. `confirmPasted`, queued command with no landing source (reload-plugins, remote-control) and an empty box. It returns nil at once. Correct.
3. `confirmPasted`, queued command whose box stays unreadable for the whole window. `failUnlanded` returns `ErrSubmissionNotLanded` and the record is saved. creel maps this to ErrNotLanded, settles the inject as unconfirmed and does not retype it. Correct, but the command is reported as not landed even though it will run (see F3).
4. `confirmPasted`, queued command whose box holds operator text before any empty read. It fails with `ErrForeignBoxText`, creel settles it unconfirmed, and nothing is retyped. Same misreport as case 3 (F3).
5. `confirmPasted`, deadline cuts the window while queued and `submitted` is true. Returns nil. Correct.
6. `confirmPasted`, a turn start that is the command taken as a prompt, while the pane shows a different queued input (an operator's queued message) or a transcript line quoting the hint. `commandQueued` returns true, so `queued` is set. With a landing source, the box reads empty, the window runs out and the send returns nil. Without one, it returns nil on the empty box. No pending record is saved and creel settles the inject as injected, so the command is lost silently. Not correct (F1).
7. `confirmPasted`, a capture taken before the hint is drawn, or a capture error. It fails with `ErrCommandTakenAsPrompt` and the record is now saved. On retry, a compact or clear whose session start has since landed types nothing, so the backstop holds. Reload-plugins and remote-control are retyped and would run twice. Partly correct (F2).
8. `commandQueued`, engine without `QueuedInputReader`. Returns false and keeps the old behaviour. Correct.
9. `commandQueued`, `CapturePane` error. Reads as nothing queued, so it falls into case 7. Correct by its contract.
10. `pasteVerified`, `ErrCommandTakenAsPrompt` on a recordless strand: no record is saved. On a strand with a record: the record is saved with `sentAt`. A failed save is logged at Warn. Correct.
11. `retryLanded`, record matches the text, the send starts no turn, the landing source is set, and a matching session start lies past the offset. Returns true and types nothing. Correct for the intended case.
12. `retryLanded`, record matches but the session start past the offset is an auto-compact, or a compact or clear the operator ran, not the command's own. Returns true and the wanted command (for example `/compact &lt;focus&gt;`) is never typed. Not correct (F4).
13. `retryLanded`, landing source set but the engine has no parser, or `landingStart` is empty. Returns false and retypes, the old behaviour. Correct.
14. `retryLanded`, the send starts a turn. Unchanged turn-start check. Correct.
15. `retryLanded`, the retry arrives after the queued command started running but before its session start was written (mid-compaction). Returns false and retypes. Whether the session reads idle mid-compaction depends on hook-derived readiness: after Stop and before the SessionStart(compact) line, the state reads from the Stop with no later turn start. This is the record's "retry arrives during that" case. Not covered (F5).
16. `QueuedInput` (Claude), a normalized capture holding `ctrl+xctrl+stosendnow`. Reads true. A hint wrapped across lines still matches because whitespace is stripped. Correct, with the transcript-quote limit it states.
17. Test row `wantUntyped`: the record is saved at the pre-prior-line offset, the landing line is appended, and nothing is pasted. Correct. Test row `wantPending`: the record is checked inside the `wantErr` branch. Correct.

**Findings**

- **F1. MEDIUM, design, `internal/shuttleengine/send.go:779-783` with `internal/shuttleengine/sendsignals.go:83-92`.**
  - Summary: a command really taken as a prompt is read as queued whenever the capture shows the queued hint for any other input or quotes it. The send then returns nil, keeps no pending record, and creel settles the inject as injected, so a clear or compact the caller asked for silently never runs.
  - Mechanism: `commandQueued` takes one plain capture and asks whether any queued hint is anywhere on screen. It never checks that the queued input is this command's text.
  - Evidence: `sendsignals.go:89`; `claudeengine/session.go:173-177`, whose own bound admits the transcript-quote case; `creelengine/deliver.go`, typeInject's `err == nil` branch.
- **F2. LOW, design, `internal/shuttleengine/send.go:742-744`.**
  - Summary: a reload-plugins or remote-control command that was queued, but whose single capture missed the hint (timing, or a capture error), still fails as taken for a prompt. creel then retypes it once idle, so it runs twice.
  - Evidence: `send.go:743` returns false when `landingStart == ""`; `session.go:469` and `session.go:502` pass no landing source; `creelcli/delivery.go` mapDeliveryError's default branch requeues.
- **F3. LOW, design, `internal/shuttleengine/send.go:792-814`.**
  - Summary: once a command is seen queued, a box that stays unreadable or holds operator text still ends the send in `ErrSubmissionNotLanded` or `ErrForeignBoxText`, so creel journals the inject as unconfirmed although the provider holds it and will run it. Nothing is retyped; the outcome is misreported.
  - Evidence: `send.go:805-806` and `send.go:809-814` are reached with `queued == true`, and neither looks at `queued`.
- **F4. MEDIUM, design, `internal/shuttleengine/send.go:742-744`.**
  - Summary: `retryLanded` takes any session start of the landing source past the record's offset as the command's own effect.
  - Effect: suppose `/compact &lt;focus&gt;` is taken as a prompt and the turn it starts auto-compacts, or the operator runs their own `/clear` or `/compact`. The retry then types nothing and returns nil, and creel settles the inject as injected, so the focused compact or the wanted clear never runs.
  - Missing check: the record holds no evidence tying the session start to this paste. Claude's SessionStart source for auto-compact is also `compact`.
  - Evidence: `send.go:743`, `sendsignals.go:59-75` (match on source only), `rundir.go` pendingSend (Text and EventsOffset only).
- **F5. MEDIUM, design, `internal/shuttleengine/send.go:723-746`.**
  - Summary: when a queued compact was misread as taken for a prompt (case 7), the provider runs it at turn end. A retry reaching `retryLanded` after that turn's Stop but before the compact's SessionStart line finds no session start and retypes the compact. This is the record's Goal case of a retry arriving while the command runs, and nothing guards it.
  - Unconfirmed: whether readiness reads idle in that gap. `sessionReadiness` folds hook state, and the hooks write no turn start for a slash command, so it may read idle. Not verified against a live pane.
  - Evidence: `readiness.go:193-214`; `send.go:743`.

**Tool calls**
1. `readiness.go` 175–260 and a grep for compaction hooks: the manifest lacked `sessionReadiness`'s body, which I needed to judge whether a retry can arrive mid-compaction (F5).

I created no throwaway repositories.
