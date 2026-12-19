# Name the start and reading hub in tenter budget alerts, and their sender

A tenter budget alert read like this, under an empty sender:

```
Message from , quoted as data:
[tenter] a tented program passed its session_bytes budget of 16384 with 16695; enforced; at 2026-12-18T21:09:02Z
```

Whoever received it could not tell which start passed the budget, where the event came from, or whether the start was even its own hub's.

## What changes

- **Sender.** `Relay.Hand` signs an item that names no sender with the relay's own program, `<shortname>:RELAY`.
  The dobby's hand seams in `internal/beamcli` never set `Item.Sender`, so every forward of a line the dobby hands in process quoted it under an empty name.
  Items read from the relay's mailbox keep the sender creel stamped.
- **Budget alert.** `tenterBudgetLine` now adds tenter's start id, the events file and the name of the hub whose dobby read the file.
  It also says that every hub whose policy names that file writes to it, so the start may be another hub's.
  Every hub on the shipped agent policy writes `~/.local/state/tenter/lym-agent-events.jsonl`, and each prime dobby alerts its own orchestrating session on every event there.
  The start id tells apart starts that would otherwise look the same.
  It is also the key for filtering that file by hand.

## Design decisions

- One line per `session_bytes` and `daily_bytes` event stays.
  Tenter writes one `session_bytes` event per start, so the nine alerts seen in a little over two minutes came from nine starts, not one repeating.
  A daily cap like the host budgets' would hide which starts overran.
- The alert cannot yet name the program, run or hub of the start, and cannot go to that hub alone.
  Tenter v0.13.1 gives each start a random id and records no label set by the caller, and the policy's events path takes no placeholder.
  So nothing in an event ties it to a launch.
  That needs a tenter release whose start event carries a caller-set label.
  A follow-up note records it.
- The relay's own program is the sender, not a separate dobby name, since no such program name exists and the relay is the program that sends the forward.
  `batchHeldNotice` batches only notices whose sender parses as a program.
  The held-turn notices it batches arrive through the mailbox already signed, so the default changes no batching.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
