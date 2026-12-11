```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the Goal point that asks for it (code-scope lens).

**Goal points.** The answer key is the decision record alone. Its `## Goal` has these points, and the record has no `Added after Discussion` entries:

- **G1 – D6.** The prime dobby's tenter budget alerts: a tenting reader of `network.proxy.events`, wired in `beamcli/dobbyprime.go`, sending through `Deps.Notice` and `KnockOffDeps.Slack`.
- **G2 – D7.** creel's daily Slack byte budget for tented senders, `creel.tented_slack_daily_bytes` in creelconfig's template named through `configengine.KeyName`, and `replyHook` warning once a day.
- **G3 – D8.** No tented-to-untented mail in one hub, across hubs at the confirm with the post-back, and across machines by envelope drop. The new tented-receiver seam is wired in `creelcli/daemon.go`, and the namespace is read in `peer_linux.go`.
- **G4.** `RevivalWrap` writes `RunState.Tented`.
- **G5.** The docs on the split's work as a whole: `docs/overview.md`'s tenting section and rows, and `docs/slack-app.md`'s credential directory.
- **G6.** `PATTERN-tent-exits` (new, with its background file) and the changed `PATTERN-agent-addressing`.

**Changes, each traced to a Goal point:**

| Change | Traces to |
|---|---|
| `dobbyengine/tenterbudget.go`, `loop.go` (Deps field, daemon fields, tick step), `state.go` (`TenterBudget`), `doc.go`, `tenterbudget_test.go` | G1 |
| `beamcli/dobbyprime.go` `hubTenterBudget`, `beamcli/dobbydeps.go` wiring | G1 |
| `tenting.EventsPath` with its export_test and `TestEventsPath` | G1 (the Goal names the events-path reader as an export) |
| `creelconfig` key, `KeyName` wrapper, template line, doc, `config_test` | G2 |
| creelengine `spendSlackBudget`, `slackBudget`, `ErrTentedSlackBudget(Repeat)`, protocol codes, `client.go` mapping, `server.go` `fail` codes, the budget calls in `postMachine` and `replyAcrossMachinesLocked`, `checkLocalSend`'s budget leg, `TestStore_TentedSlackBudget` | G2 |
| `slackcli/hook.go` budget-spent action and its `hook_test` rows | G2 |
| `lymdirs.CreelSlackBudgetDirName` | Forced by G2: D7's state file must sit outside every tent, and `PATTERN-lym-files` says only `lymdirs` names such paths |
| creelengine `Tenting` seam, `senderTented`, `judgeReceiver`, `refuseTentedReceiver`, `relaunchWayForward`, `Sender.Tented`, `server.go` resolve and Options, `pool.go` field | G3 |
| `checkLocalSend` and `relayReplyCheck` rewiring in `verbs.go` | G3 |
| `peer_linux.go` / `peer_other.go` `otherNetNamespace`, `peer_netns_linux_test.go` | G3 |
| Cross-hub `Tented` in journal, fold, carry, `HubMail`, `Confirm`, `Deliver` drop, `outbound.go` attempt and `noticeReturnedLocked`, `crosshub.go` | G3 |
| Cross-machine `Tented` in `MachineOutbound`, `MachineMail`, `DeliverMachine` drop, `MachineEnvelopeTented`, `MachineEnvelopeWidth` | G3 |
| `slackengine` envelope format and parse, `bridgeout`/`bridgein` pass-through, `bridgemessage_test` rows | Forced by G3: D8 has "the envelope carries the sender's tenting", and slackengine owns the envelope. The record's Scope list leaves it out, but that list is the writer's own claim, not the measuring stick |
| `creelcli/tenting.go`, `daemon.go` wiring, `doc.go`, `tenting_test.go` | G3 (the Goal asks for the seam that `creelcli/daemon.go` wires) |
| `shuttleengine.LaunchTented` | G3 (an orch receiver is judged through `orchengine.State.RunDir`) |
| `shuttleengine/tenter.go` `reviveRecordingTented`, `recordRevivalTented`, `revivalOutcome`, `reviveLine` rename, `doc.go`, `tenter_test` rows | G4 |
| `tentcredentials_test.go` and `TestTentAccount` call-site renames | Forced by G4's `revivalLine` → `reviveLine` rename |
| creelengine `doc.go` "Tented senders" section and config paragraph | Forced by G2 and G3 (package doc of changed behaviour) |
| `docs/overview.md`: tenting passage, the dobby, creel, creelengine, boardcli, selfreportcli, landingshed and githubclient rows, the intake, selfreport and Finalize lines | G5 ("the docs on the split's work as a whole", whose acceptance rows name these modules) |
| `docs/slack-app.md`: credential-directory resolution and old-place window | G5 |
| `PATTERN.md` two lines, `pattern/PATTERN-tent-exits.md`, `pattern/PATTERN-agent-addressing.md` section | G6 |
| `cutHost`'s removal of control characters from the host | Partly untraced: D6 asks only for the cut to 253 bytes (see the finding below) |

**Goal points, each with the changes that build it:**

- **G1:** the dobby engine, the beamcli wiring and the tenting `EventsPath` reader. Built.
- **G2:** creelconfig, creelengine's budget and codes, and the slackcli hook. Built.
- **G3:** the creelengine seam and paths, `peer_linux`, the creelcli seam, the slackengine envelope and `LaunchTented`. Built.
- **G4:** shuttleengine's `reviveRecordingTented`. Built.
- **G5:** `docs/overview.md` and `docs/slack-app.md`. Built.
- **G6:** `PATTERN.md` and the two `pattern/` files. Built.
- **`Added after Discussion`:** none in the record.

No Goal point lacks a change. No commit in the range carries a `Pattern-Departure:` trailer, and none is needed.

**Findings**

1. **NIT · scope** · `internal/dobbyengine/tenterbudget.go` `cutHost` (diff 008, lines 320–332)
   - **Summary:** the alert line drops the host's control characters. D6 asks only that "the line cuts it to 253 bytes, the longest DNS name". The stripping is a small behaviour the Goal does not ask for, but it serves the same purpose (the host is text the tented program chose). The summary claims it ("it loses its control characters", `_lym/landing/summary.md` line 13). No test pins it.
   - **Evidence:** `tenterbudget.go` diff lines 320–327; decision record D6, "The host is text the tented program chose, so the line cuts it to 253 bytes".
   - **Fix:** keep it and treat it as part of D6's host handling, or record it. It is not worth reverting.

Outside this lens, for the affected-set fork: `docs/overview.md`'s `internal/creelconfig/` row (line 429 in the diff context) still describes only the trusted hubs, not the new key.

Tool calls: none. Throwaway repositories created: none.
