```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each decision's mechanism on one concrete case and checked whether the end state meets the decision's own purpose.

Decisions walked:
- D1: case is the orch accepting at `halts` over an open BLOCKING finding. `accept-held` reads orch, so `circling.go` passes the accept and no step needs a level drop. Purpose met.
- D2, spent budget: case is `full` with an open BLOCKING finding. `blockingEscalates` asks `blocking-escalate` (lym), so the Bouncer escalates. The orch then accepts, `accept-held` reads orch, and the accept passes. Purpose met.
- D2, hard cap: case is `full`, an open BLOCKING finding, no grant. `awaitsOperator` asks `accept-held` (orch), so the round is not marked. `ExtraRoundOpen` reads the new hard-cap mark and `hard-cap-extend` reads lym, so the extra round opens. `drive.go:822` gates on `acceptHeld()`, which is false, so the driver never sets the mark in its facts. Purpose met.
- D3: case is the orch settling a `queue-move` at `halts`. It writes one pane line with no `[operator]` opener. Purpose met.
- D4: case is a knock-off open past `remind_after_min` with the presence at slack. The reminder line `<slug>: knock-off <key> open for N minutes` posts through `slackProgramPost`, and the relay posts it unfiltered. Purpose met. Answering it is broken; see D6.
- D5, operator mail: case is an operator Slack message at `full` delivered at a tool boundary. `forward` posts from `<shortname>:SLACK` and the claim's Ack journals `read`. At Stop the turn hook runs first (`creelStopHookCommand`) and queries `Log{From: SLACK, To: strand}`; the read entry's From is the sender and its To the holder. The hook must filter `Event == "read"` itself, then it posts. Purpose met.
- D5, mail handed at Stop: the turn hook runs before creel's Stop claim, so the recorded turn end precedes the read and the next Stop posts the answer. Purpose met, but the record names neither this delivery path nor the ordering it depends on.
- D5, relay notice: case is a `[slack relay]` notice mailed to the orch. It is also signed `<shortname>:SLACK`, so it counts as a pending answer and the next final text posts. Purpose not met.
- D6, old knock-off: case is a thread reply under a knock-off posted 26 hours ago. `scanThreads` reads History only from now minus `threadRetention` (24h), so the parent is never listed and the reply is never read. Purpose not met.
- D6, reminder reply: case is a thread reply under the dobby's reminder line. The parent opens with no knock-off opener, so the reply is forwarded with no header and no tie to its item. Purpose not met.
- D7: case is the `slack-operator-only` row. Go acts on its `lym` cells through the hook (`slackcli/wiring.go:155`), but D5 says role text alone holds the orch's own posts. The record does not say which single enforcement value the row gets. Purpose not met; this belongs more to other lenses.
- D8, prime write: case is `lym config beam --set autonomy_cells.accept-held@full=held` in the prime. The key splits as a dot-free per-name name, the write goes through the default layer under `refuseHubWrite`, and the commit re-renders the board. Purpose met.
- D8, beam landing: case is a beam that changed a cell, landing. `ChangedKeys` flattens to the leaf `autonomy_cells.accept-held@full`, and the exact `slices.Contains` against `autonomy_cells` misses it, so the notice still names the cell. Purpose not met.
- D9: case is `full` with an override file that does not parse. `accept-held` answers held, circling refuses naming the place, the Bouncer marks the hard-cap round, and `held-round-hold` (lym) holds. Purpose met.
- D10: case is the orch reading `lym beam autonomy` after an override. Role prose names row ids and the cell is read at call time. Purpose met.
- D11: case is a prime write of an `autonomy_cells` cell. `touchesBoardSetting` matches the top segment `autonomy_cells` once `BoardSettingKeys` lists it, so the board re-renders. Purpose met.
- D12: glossary prose only, no mechanism. Met.

Findings:

1. BLOCKING, design, `_lym/discussion/decision-record.md#D6`. A thread reply under a knock-off posted more than 24 hours ago never reaches the orch. `scanThreads` lists threads only from now minus `threadRetention`, and D4 has the knock-off wait with no time-out. Evidence: `internal/slackengine/inbound.go:590-600`, `internal/slackengine/channelmap.go:12-13`.

2. MEDIUM, design, `_lym/discussion/decision-record.md#D5`. The pending-answer rule counts every `read` event of mail from `<shortname>:SLACK`. The relay's own `[slack relay]` notices come from that same program, so the orch's next final text posts to Slack though no operator message came. That breaks D5's Bound. Evidence: `internal/slackengine/inbound.go:663-664`, `outbound.go:413`, `keeper.go:623`, `holder.go:564`, `relay.go:347`, `bridgechannel.go:204`.

3. MEDIUM, design, `_lym/discussion/decision-record.md#D8`. Adding `autonomy_cells` to `unnamedBeamKeys` does not keep its changes out of the landing notice. `ChangedKeys` yields leaf keys such as `autonomy_cells.accept-held@full`, and `configChangeNotice` matches them exactly. Evidence: `internal/configengine/changedkeys.go:92-103`, `internal/landingshed/finalize.go:950`.

4. MEDIUM, design, `_lym/discussion/decision-record.md#D6`. A thread reply under the dobby's knock-off reminder, the only recent post for an old knock-off, is forwarded with no header. The reminder line opens with no knock-off opener, so the answer reaches the orch with no tie to its item. Evidence: `internal/dobbyengine/waitreminder.go:247`.

5. LOW, design, `_lym/discussion/decision-record.md#D5`. The list of delivery paths omits creel's Stop claim. Its correctness rests on the turn hook running before that claim, which the record does not pin. The hook must also filter `Event` itself, since `LogFilter` has no event field. Evidence: `internal/shuttleengine/claudeengine/settings.go:133-155`, `internal/creelengine/log.go:69-74`, `internal/creelengine/verbs.go:506-580`.

Tool calls:
- Grep of `hubgeom.BoardSettingKeys` and its callers: the manifest did not cover D11's re-render trigger.
- Read of `internal/configcli/configcli.go:845-880` (`touchesBoardSetting`): to see whether a write's key matches the shown key by top segment.

I created no throwaway repositories.
