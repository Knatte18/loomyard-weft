```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change, find what reads or describes it, and report whatever the diff leaves wrong.

**Per change: the affected set, and whether the diff covers it**

- **`ParseBridgeMessage` / `FormatBridgeMessage` / `MachineEnvelopeWidth` (`tented=1`):** callers are `bridgein.handle` and `bridgeout.sendOne`, both updated. Tests: `TestBridgeMessage` has new accepted and refused rows, and the width bound now includes `Tented`. The `creelengine` doc and the summary's older-peer claim agree with the code. Covered.
- **`HubMail.Tented` / `Confirm` / `Deliver` / `codeTentedReceiver`:** `outboundWorker.attempt`, `noticeReturnedLocked`, the `fold`/`journal` carry records and `TestDaemon_CrossHubTentedMail` are all updated. Covered.
- **`MachineMail.Tented` / `MachineOutbound.Tented` / `DeliverMachine` drop:** `TakeMachineOutbound`, `bridgeout`, `bridgein.deliver` and `TestStore_TentedMachineMail` are updated. Covered.
- **`Sender.Tented`, `Options.Tenting`, `Store.SetTenting`, the `Tenting` seam:** `server.Run`, `resolve`, the test rig and `creelcli` `daemonOptions` / `newHubTenting` are wired, and the `creelengine` and `creelcli` doc.go files are updated. `seam_enforcement` holds: `creelengine` imports neither `shuttleengine` nor `reedengine`. Covered.
- **New `CodeTentedSlackBudget*` codes / `ErrTentedSlackBudget*`:** `client.exchange`, `daemon.fail` and `slackcli` `replyHook` are updated, with hook rows in `hook_test`. Covered.
- **`checkLocalSend` replacing `slackRelayCheck` in `post` / `relayReplyCheck`:** both call sites are in `verbs.go` and covered.
- **`creel.tented_slack_daily_bytes`:** `template.yaml`, `config.go` (`CategoryConfinement`), `doc.go`, `config_test` and the overview creel passage (line ~1125) are covered. The **overview module row for `creelconfig` is not updated** (finding 1). PATTERN-config-key-names holds: the key is rendered through `creelconfig.KeyName` → `configengine.KeyName`.
- **`lymdirs.CreelSlackBudgetDirName`:** its only user is `creelcli/tenting.go`. PATTERN-lym-files holds: the name comes from `lymdirs` and the lock from `state.UpdateJSON`, which uses `lock`. Covered.
- **`revivalLine` → `reviveLine` + `reviveRecordingTented`:** the call sites in `tenter_test` and `tentcredentials_test` are updated. **Five failure messages in `tenter_test.go` still name `revivalLine(`** (finding 3). The `shuttleengine` doc.go is updated.
- **`shuttleengine.LaunchTented`:** its production caller is `creelcli.orchTented`; it is also used in `tenter_test`. Covered.
- **`tenting.EventsPath`:** caller is `beamcli.hubTenterBudget`, with `TestEventsPath` and the package doc updated. Covered.
- **`dobbyengine` `TenterBudgetDeps` / `State.TenterBudget` / `alertTenterBudgets`:** `loop.go` (`Deps`, tick step), `dobbydeps.go`, `dobbyprime.go`, the `doc.go` login-keep ordering line, the overview dobby row and the dobby passage are all updated. Covered.
- **`replyHook` budget drop:** the cobra `Long` help and the doc comment are updated. The **overview's Slack passage (line 1153–1154), which spells out what the turn-end hook posts, has no budget drop and no once-a-day warning** (finding 2).
- **Declared PATTERN changes:** the `PATTERN.md` lines for `PATTERN-tent-exits` (added) and `PATTERN-agent-addressing` (changed) match the declared text word for word. Both background files land, and every test they name exists (checked by grep in the manifest). Landed.
- **Commit messages:** the three commits carry no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers. None is needed for a PATTERN departure, and no existing test check is loosened. The abort-on-untented revival choice is not a PATTERN departure, so there is nothing for this lens to raise.
- **Stencils:** no stencil names tenting, the creel refusal or the hook's budget behaviour (grep found none). None affected.

**Findings**

1. **LOW · consistency · `docs/overview.md:430`**
   - **Summary:** the `internal/creelconfig/` module row still says the config holds only "the shortnames of the hubs whose orch this hub obeys". It does not mention the new `creel.tented_slack_daily_bytes` budget, which `internal/creelconfig/doc.go` now documents.
   - **Evidence:** `docs/overview.md:430`; `internal/creelconfig/doc.go` (diff 005).
2. **LOW · consistency · `docs/overview.md:1153`**
   - **Summary:** the Slack passage says the turn-end hook "posts each turn's final reply to its channel". It does not say that a reply refused on the tented senders' daily Slack budget is dropped, with a warning once a day. The hook's own help (`internal/slackcli/hook.go`, diff 011) now states that behaviour.
   - **Evidence:** `docs/overview.md:1153-1154`.
3. **NIT · consistency · `internal/shuttleengine/tenter_test.go:429`**
   - **Summary:** after the rename, `TestRevivalLine`'s failure messages still name `revivalLine(%q)`, a function that no longer exists. They now call `reviveRecordingTented`.
   - **Evidence:** `tenter_test.go:429, 434, 437, 440, 444`.

Tool calls:
1. Grep of the `pattern/` heads, the docs naming `creel.yaml`/`trusted_hubs`, the `CategoryConfinement` users, the hook-action docs and the `revivalLine` leftovers. The manifest held no docs or test search for these changed names.
2. Read of `layers_test` confinement rows, the overview Slack hook passage (lines 1150–1160), the stencils naming tenting and the pattern-lint tests. These were needed to settle findings 1 and 2 and the stencil set, and the manifest lacked them.

No throwaway repositories created.
