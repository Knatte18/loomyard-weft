```yaml
lens: existing-paths
outcome: reported
```

Task: existing-paths lens. For each state the record changes, trace the code that already writes, resets or reads it, and say whether the decision survives that path.

**Paths traced**

- D5, pending answer, the relay's own `[slack relay]` notices: **breaks.** These notices are posted to orch strands from the same `<shortname>:SLACK` program mailbox that forwards the operator's messages:
  - `internal/slackengine/inbound.go:663`
  - `internal/slackengine/outbound.go:413`
  - `internal/slackengine/keeper.go:623`
  - `internal/slackengine/holder.go:564`
  - `internal/slackengine/bridgechannel.go:204`
  - `internal/slackengine/relay.go:347`
- D5, pending answer, creel's Stop claim (handing mail at turn end and continuing the turn): **survives.** The turn hook runs before creel's Stop delivery (`internal/shuttleengine/claudeengine/settings.go` `creelStopHookCommand`), so the read lands after the recorded turn end and the next turn end posts the answer. The record does not list this path, and does not name the ordering it relies on.
- D5, turn-end hook's level read (`internal/slackcli/wiring.go:154-155`, `Decide(ActionSlackOperatorOnly, …, true)`): survives. The row takes no override.
- D5/D4, dobby reminders and knock-off posts through `slackProgramPost` (`internal/beamcli/dobbydeps.go:925,933-950,958`, `internal/beamcli/dobbyautonomy.go:93`): survive, because the relay is unfiltered.
- D6, the inbound thread scan (`internal/slackengine/inbound.go:590-616`, `scanThreads` with `threadRetention`, `internal/slackengine/channelmap.go:13`): **breaks** D4's wait with no time-out.
- D6, a thread reply under a dobby reminder line (`internal/dobbyengine/waitreminder.go:222,247`): **breaks** the tie to the item. The parent does not open with a knock-off opener, so no header is quoted.
- D8, the landing notice (`internal/landingshed/finalize.go:927,942,950` with `internal/configengine/changedkeys.go:92-103`): **breaks.** The notice still names the key.
- D8, Guard closing the local layer (`internal/configengine/layers.go:231` `LocalDenied`, every category except None): survives.
- D8, the per-name map set path (`internal/yamlengine/set.go:258,561-568`) and the template judgment (`internal/configengine/layers.go:543-545`): survive. `env.vars: {}` (`internal/envconfig/template.yaml:5`, `internal/envconfig/config.go:51-52`) is an existing per-name map of scalars that already goes through the same prune and check paths.
- D2, sheddriver reading the operator-alone mark (`internal/sheddriver/drive.go:822`, gated on `d.acceptHeld()`): survives. At `full` with no override the mark is neither read nor set, which matches D2.
- D2, `decideVerbs` (`internal/shedadapters/bouncerdecision.go:355`, through `awaitsOperator`): survives, since it follows the split hook.
- D2, `escalateRecording` re-reading the recorded mark (`internal/shedadapters/bouncer.go:1731-1737`): survives for new records.
  - A record written before the change at `full` still carries the old mark, which nothing re-derives.
  - Only a round in flight at upgrade time is affected, so I report no finding on it.
- D7, the readers of the `slack-operator-only` row: **breaks** D7's either/or (finding 4).
  - The turn-end hook is the only Go reader (`internal/slackcli/wiring.go:155`).
  - D5 leaves the orch's own posts to role text.
  - So the row is part code and part text, and D7 gives it one enforcement value.

**Findings**

1. **BLOCKING, design, `_lym/discussion/decision-record.md#D6`**
   - Summary: a thread reply to a knock-off posted more than 24 hours earlier never reaches the orch. D4 has a knock-off wait with no time-out, but the relay only reads replies in threads started within `threadRetention` (24h).
   - A reply under the dobby's reminder line, the only recent post for an old knock-off, does reach the orch but with no header quoted, because a reminder opens with no knock-off opener.
   - Either way the operator's answer is lost or comes with no item attached. The record does not mention this.
   - Evidence: `internal/slackengine/inbound.go:590-616`, `internal/slackengine/channelmap.go:12-13`, `internal/dobbyengine/waitreminder.go:222,247`.
2. **MEDIUM, design, `_lym/discussion/decision-record.md#D5`**
   - Summary: D5 treats any creel `read` of a message from `<shortname>:SLACK` as an operator answer pending. The relay also mails orch strands `[slack relay]` notices from that same program.
   - After the orch reads such a notice, its next turn's final text, a status line rather than a reply, is posted to Slack at `halts` and `full`. That contradicts D5's Bound and the operator's rule that Slack gets only what needs them.
   - When the notice is about a refused post, the reply it triggers can be refused again, which feeds another notice.
   - Evidence: `internal/slackengine/inbound.go:28,663`, `internal/slackengine/outbound.go:413`, `internal/slackengine/keeper.go:623`, `internal/slackengine/holder.go:564`, `internal/slackengine/relay.go:347`, `internal/slackcli/wiring.go:389`.
3. **MEDIUM, design, `_lym/discussion/decision-record.md#D8`**
   - Summary: putting `autonomy_cells` in `unnamedBeamKeys` does not keep it out of the landing notice. `ChangedKeys` flattens each file to leaf keys such as `autonomy_cells.accept-held@full`, and `configChangeNotice` matches keys with an exact `slices.Contains`.
   - So each changed cell is still named, and the orch is told to re-apply it on the parent's copy, whose file the lookup reads.
   - The match has to be on the key's prefix.
   - Evidence: `internal/configengine/changedkeys.go:92-103`, `internal/landingshed/finalize.go:927,950`.
4. **MEDIUM, consistency, `_lym/discussion/decision-record.md#D7`**
   - Summary: `slack-operator-only` fits neither of D7's two values.
   - Go acts on its `lym` cells only for the turn-end hook (`internal/slackcli/wiring.go:155`), while D5 says role text alone holds the orch's own relay posts.
   - Under D7's reference scan the row would be marked `code` and pass, even though code does not hold the orch-post half of its text.
   - Evidence: `internal/slackcli/wiring.go:154-155`, `internal/slackcli/hook.go:175`, decision record D5 Bound and D7.

Tool calls: none. Everything above came from the inherited context.
