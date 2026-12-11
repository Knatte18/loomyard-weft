```yaml
lens: bound-breaker
outcome: reported
```

My lens is bound-breaker: I attacked each bound, guarantee and claim about existing code in the decision record.

**Claims attacked:**
- D5, "a reply reaches Slack only from a turn that ends after an operator message was delivered": **broken.**
- D5, every delivery path journals `read` through `journalReadLocked`, and the pending answer survives a mid-turn delivery: **held, but rests on an unstated hook order.**
- D5, an interrupted turn fires no turn-end hook: **held** as Claude Code's documented behaviour. It is unpinned, so it is left to the handler.
- D5, the relay posts every message `outboundRoute` accepts, and reminders still post: **held** (outbound.go:206-216, dobbydeps.go:925).
- D6, a thread reply under a knock-off reaches the orch with its header: **broken** for any knock-off older than 24 hours, and for a reply under a reminder.
- D6, `Replies` returns the parent first, `readThread` skips it and `handle` drops bot messages: **held** (inbound.go:89-91, 632, 682).
- D6, the parent is escaped and may open with a mention: **held** (outbound.go:211-216, knockoffmention.go:117).
- D8, listing the key in `unnamedBeamKeys` means a change is never named in the landing notice: **broken.**
- D8, Guard closes the key to the local layer: **held** (configengine/layers.go:231, `LocalDenied` covers every category but None).
- D8, the `<action>@<level>` shape passes `splitPerNameKey` and `templateValueAt`: **held** (set.go:561-568, layers.go:543-545). The env module's `vars: {}` per-name map of scalars already works the same way (envconfig/template.yaml:5).
- D8, the task-strand worktree-layer refusal lets a beam's orch through: **held** (outbound.go:243-245, hubwide.go:67-70).
- D8 and D9, a narrowing override in an unread place is never lost: **held** as written. A refused override reading as unset is stated outright.
- D2, the hard-cap mark asks `accept-held`, and sheddriver reads it only under `acceptHeld()`: **held** (drive.go:822).
- D2, `blocking-escalate` reads `none`/`none`/`lym` with `lym` when unread, which keeps today's behaviour: **held** (bouncer.go:1626-1628 against wiring.go:937-941).
- D7, a row is `code` only when Go acts on every one of its cells: **broken** for `slack-operator-only`.

**Findings:**

1. **MEDIUM, design. Location: `_lym/discussion/decision-record.md#D5` (Reply bullet and Bound).**
   - Summary: the pending-answer rule counts any `read` of a message from `<shortname>:SLACK`. The relay also sends its own `[slack relay]` notices from that program. So after a relay notice is read, the orch's next turn-end text is posted to Slack at `halts` and `full`, though no operator message came in. That breaks D5's Bound, which also calls those notices plumbing outside the rule.
   - Counterexample: a keeper or holder notice is mailed to the orch, the orch reads it and ends its turn, and the hook posts the turn's status text.
   - Evidence:
     - The same SLACK mailbox posts notices at inbound.go:663-664, holder.go:564, keeper.go:623, bridgechannel.go:204, relay.go:347 and outbound.go:413.
     - The operator's forwarded mail goes through the same mailbox, with no prefix (inbound.go:777).
     - The `relayNoticePrefix` is `[slack relay]` (inbound.go:28).

2. **BLOCKING, design. Location: `_lym/discussion/decision-record.md#D6`.**
   - Summary: the thread path D6 relies on stops reading a thread 24 hours after its parent was posted. D4 has a knock-off wait with no time-out, so an operator's thread reply under a knock-off older than a day never reaches the orch, and nothing says so.
   - A reply under the dobby's newer reminder line is read. But the reminder opens with no knock-off opener, so no header is quoted and the answer is not tied to its item.
   - Evidence:
     - channelmap.go:13 sets `threadRetention = 24 * time.Hour`.
     - inbound.go:592, in `scanThreads`, reads only threads started inside that window.
     - The reminder lines are `<slug>: knock-off <key> open for N minutes` and `<slug>: waiting at ...` (waitreminder.go:222,247).

3. **MEDIUM, consistency. Location: `_lym/discussion/decision-record.md#D8` (landing-notice sentence).**
   - Summary: `configChangeNotice` matches `unnamedBeamKeys` exactly against flattened leaf keys. A change to `autonomy_cells.accept-held@full` never equals `autonomy_cells`, so the notice still names each changed cell and tells the orch to re-apply it on the parent.
   - Counterexample: a beam forks from a prime that holds `accept-held@full`, then changes it. Base and parent both hold the key, so the beam-landing skip does not apply either.
   - Evidence:
     - changedkeys.go:92-103: `flattenInto` emits `prefix.key` leaves.
     - finalize.go:950: `slices.Contains(unnamedBeamKeys, key.Key)`.
     - finalize.go:951: the beam-landing skip applies only when base and parent are both absent.

4. **MEDIUM, consistency. Location: `_lym/discussion/decision-record.md#D7`, with D5.**
   - Summary: `slack-operator-only` gets a single enforcement value but is held two ways. Go enforces its `lym` cells for the turn-end hook, through `Decide` at slackcli/wiring.go:155. D5's Bound says "The role text alone holds the orch to knock-offs" for the orch's own `lym creel post`.
   - Under D7's test the row reads `code`, because Go references its constant, and passes. The cell's new text then claims more than code enforces, which is the drift the entry asks the field to rule out.
   - Evidence: slackcli/wiring.go:154-155; D5's Bound in decision-record.md.

5. **LOW, design. Location: `_lym/discussion/decision-record.md#D5` (delivery paths).**
   - Summary: D5's list of delivery paths leaves out creel's Stop claim. That claim hands mail over at turn end and continues the turn, and its Ack journals the `read`.
   - The pending answer comes out right only because the Slack turn hook runs before creel's delivery inside the one merged Stop command. Claude Code runs an event's hooks in parallel, so separate hooks would lose that order, and the record neither states nor pins it.
   - If the order flips, the read lands before the recorded turn end. The hook then posts the pre-answer text, and the next turn's answer posts nothing.
   - Evidence:
     - claudeengine/settings.go:133-153, `creelStopHookCommand`: "A non-empty turnHookCommand gets that input first".
     - The Stop claim: verbs.go:506-580 and creelcli/hookread.go:156.

Tool calls:
- grep of `internal/shuttleengine/codexengine` for a turn hook: I needed to know whether another engine runs the Slack Stop hook in a different order, and my context had only the Claude engine's settings. It has none.

I created no throwaway repository.
