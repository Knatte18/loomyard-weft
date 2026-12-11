```yaml
lens: fix-claims
outcome: reported
```

Task: fix-claims lens. Check that every claim the fix added or rewrote holds against the code at HEAD.

**MEDIUM: D7 points the claim about three rows' `lym` cells at one site that covers only one of them.**
- Changed text, D7: "`darn-from-triage`, `motif-from-note` and `tidy-remove-note` have a `lym` cell Go acts on (`internal/dobbyengine/triage.go:86`)".
- `triage.go:86` asks `Decide` for `ActionDarnFromTriage` only.
- `tidy-remove-note`'s `lym` cell is acted on at `internal/dobbyengine/tidy.go:343` (`Decide(stopclass.ActionTidyRemoveNote, …) == VerdictLym`).
- Outside `internal/stopclass`, the only production reference to `motif-from-note` is a table entry at `internal/dobbyengine/triageagent.go:77`. That entry pairs the action with prompt text, so the claim that Go acts on that row's `lym` cell is not shown by the cited line, or by any `Decide` call I found.
- The fix should cite a site for each row, or drop `motif-from-note` from the "Go acts on" claim. Note that D7's per-row rule already makes it `text` either way.

Every other added claim I checked holds:
- **D2:** `bouncer.go:1624-1628` and `bouncer.go:1771-1794`, `extraround.go:41-47`, `drive.go:822`, and `acceptHeld` naming the read failure's cause (`circling.go:97-107`).
- **D5, reply posting:** the hook posts its replies to `<shortname>:SLACK` from the orch strand (`hook.go` `replyHook`). The prompt hook's log query is at `hook.go:143`.
- **D5, the `read` event:** it is journaled through `journalReadLocked` from `markNoticeRead` (`deliver.go:821-833`) and from `Reading.Ack` (`verbs.go:854`). That covers both claimed readings and the read verb's reading.
- **D8, the hub-write guard:** it is set for the config verbs at `configcli.go:526,890`, so the default layer is guarded.
- **D8, the beam orch passing:** a beam orch's name carries its slug, since `replyHook` and `outboundRoute` both apply `agentname.TaskSlug` to an orch strand.
- **D8 and D9, the `held` override:** `held-round-hold` reads `lym` at `full` (`actions.go:449-452`), and the narrowest-verdict answers in D9 agree with D8's allowed sets.

Throwaway repositories created: none.

Tool calls:
1. One Bash call read `verbs.go:829-870` (`Ack`), `hook.go:138-200` (`replyHook`), the production references to `ActionMotifFromNote` and `ActionTidyRemoveNote`, where `hubWriteGuard` is assigned, and `circling.go` `acceptHeld`. My context had none of these spans; it held only grep line numbers or the reviewer's citations.
