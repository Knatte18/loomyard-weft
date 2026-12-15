```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens, meaning what the diff's changes force outside the lines it touches.

**List: per change, the set found**

1. **Refusal mail, a new message to the orch**
   - Role text `orch-role.md:25-26`: covered.
   - `orch-template-handoff.md` ("No reply is needed") and `orch-template-handoff-soft.md`: still true.
   - `orch-template-note.md` ("the path the note request names"): still true, since the refusal names the same path.
   - `internal/orchengine/doc.go`: covered.
   - Creel hold: only the owner's mail passes, and the refusal is signed by the same program as the note request. Covered.
   - Paths that leave the phase with a refusal unread:
     - passed gate: covered by a withdraw.
     - another strand: covered by `resetForOtherStrand`'s withdraw.
     - `toIdle` from `tickHandoff`: **not covered** (finding 1).
2. **`State.RequestID` now means the newest mail asking for the note**
   - Writers `sendStep`, `adoptPending`, `enter`, `tickIdle`, `toIdle` and `ResetForFreshLaunch`: covered.
   - Readers `readReplies` and `requestReadAt`: covered. The first read time is saved before a refusal can be posted.
   - `watcher_test.go` helpers: covered.
3. **New state key `defer_refusal`**
   - Cleared by `toIdle` and `ResetForFreshLaunch`.
   - `PATTERN-tolerant-records`: state is rewritten through `internal/state`, so covered.
   - `lym orch status` and `lym orch withdraw` print neither the key nor the request id, and nothing asks them to.
4. **`readReplies` and its constants moved, behaviour changed**
   - Callers are `readMailbox` and `readMailboxAtStart` (`watchloop.go:127`). The start read still declines with `errNotBound`. Covered.
5. **New stencil `orch-template-defer-refused`**
   - Embed, registry entry, name constant and renderer: covered, like its siblings.
   - `PATTERN-stencil-ownership`: orch stencils are exempt from the parent and edit directives. Covered.
6. **Note gate now depends on the refusal's read time**
   - Package doc and `tickHandoff` doc: covered.
   - Turn-end recording in claudeengine's Stop hook: the diff describes it wrongly (finding 2).
7. **`watcher.go` shrunk**
   - Ratchet entry is 1153, the file's actual count: covered under `PATTERN-file-length`.
8. **`fakeCreel.Withdraw` now removes unread posts**
   - It matches the real withdraw for unread, unreserved mail from the watcher. The separate fakes in `internal/orchcli` are unaffected.
9. **Rules and commit**
   - No PATTERN changes are declared, and no rule document describes the old silent ignore.
   - The commit carries a `Root-Cause:` trailer that names the real defect. There is no departure trailer.
10. **CLI help and config comments on deferral** (`status.go`, `distill.go`, `refresh.go`, `template.yaml`, `config.go`)
    - They speak of soft deferrals or the note request's read only: still true.

**Findings**

1. **MEDIUM, design.** `internal/orchengine/watcher.go`, `tickHandoff`
   - Summary: an abort of the note phase leaves an unread refusal in the orch's mail, and it then asks for a note for a cycle that has ended.
   - Both abort paths, "session asked a question during the handoff" and "handoff timed out", call `toIdle`. That clears `DeferRefusal` and `RequestID` and releases the hold, but withdraws nothing.
   - Before this diff the timeout could not leave unread cycle mail, since it counts from the read of the only mail. The refusal breaks that.
   - Example: the orch defers, the refusal is posted, and the orch asks a question in the same turn before it reads the mail. The cycle goes idle. The orch then reads that the cycle "is still waiting for your orch note" and writes a note nothing consumes.
   - Fix: withdraw an unread refusal on these two aborts too, handling a removed resume line as `settleDeferRefusal` does.
   - Evidence: `watcher.go` `tickHandoff` (the two early `toIdle` returns) and `toIdle`; `watcher_replies.go` `settleDeferRefusal`, the only new withdraw; `orch-template-defer-refused.md:5`.

2. **LOW, consistency.** `internal/orchengine/watcher_replies.go`, `settleDeferRefusal` doc comment
   - Summary: the comment gives a reason the Stop hook contradicts.
   - It says a turn end "that hands the mail out and continues the turn carries the second of the read, and so never counts". Claude's Stop hook command exits before recording when it hands out mail, so that turn end writes no event at all.
   - The check is still needed for another case: a turn end recorded before an idle orch was woken by the refusal.
   - The same wrong reason is in `watcher_replies_test.go` (the comment above the "defer turn" event) and in the "Note gate" bullet of `_lym/landing/summary.md`.
   - Fix: state the real case in all three places.
   - Evidence: `internal/shuttleengine/claudeengine/settings.go`, `creelStopHookCommand` ("having appended nothing to the events file") and `creelStopDelivery` (`&& exit 0`).

**Tool calls (4)**
- Grep for texts and symbols describing the note phase, plus `state_test.go` round-trip and reset tests: the manifest had no search of docs and CLI help, nor those test bodies.
- Grep for stencil tests and for readers of the state in `internal/orchcli`: not in the manifest.
- `watchloop.go` `readMailboxAtStart`, and the deferral texts in `status.go`, `withdraw.go`, `distill.go`, `refresh.go` and config: the second caller of `readReplies` and the CLI texts were not in context.
- `orch-role.md` top, `orch-template-note.md`, and pattern mentions of watcher mail: context held only the role's hunk.

No throwaway repository was created.
