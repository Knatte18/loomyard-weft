```yaml
lens: fix-code-consistency
outcome: reported
```

Lens fix-code-consistency: the change set agrees with its surroundings, with one LOW finding.

- **LOW — a doc the F7 change leaves stale.** The text is `internal/creelengine/doc.go:547`: "A message both carried is settled by the first settle, and the second changes nothing."
  - `SettleMachineDelivered` (`internal/creelengine/machinemail.go:199-203`) now returns early for a message returned with a `MachinePeerRefused` reason, so this sentence holds more often than before.
  - A message returned for another reason, such as the hour, is still settled delivered by a later settle, and its sender gets a late notice.
  - `internal/creelengine/doc.go:548-549` says the peer service returns a refusal over a link but not that it stays returned.
  - This is a gap in an adjacent doc, not a wrong statement. It needs no change unless the doc is meant to cover the late-delivery cases.

Searches I reran (F10, F3, F5, F7):
- **F10 set (docs that name the relay as the only carrier):** no stale site remains.
  - The grep for "relay's program client", "only the relay" and "hands it to the relay" finds only test names in `internal/creelcli/cli_test.go:2214,2251`, which describe the relay's own client.
  - The grep for `link.go` header wording finds only the rewritten header.
- **F3 set:** no sibling doc repeats the dropped "whichever route" claim. The `MachineMail.Deliver` interface doc in `lymnet/peerservice/mail.go` ("An error says the hub gave no answer") agrees with the new carrier and stand-in behaviour.
- **F5:** `Deliver` still turns daemon refusals into refusals, which matches the relay's inbound path. `Settle` no longer swallows them.
- **PATTERN files:** the two PATTERN edits leave no stale "held by review alone" sentence for the mail stand-in.
- **F1 and F6** are the parent's decisions, so I checked nothing for them.

Throwaway repositories created: none.

Calls made:
1. `grep` over `.go` and `.md` for the relay-only carrier and stale-claim wording. I needed it because my context held only the files the fixer read, not their neighbours.
2. `grep` for `MachinePeerRefused`, the stand-in and the late-delivery text in non-test files. I needed it to find docs outside the fixed files.
3. `Read` of `internal/creelengine/doc.go` 538-562. I needed it because the engine package doc was not in my context.
